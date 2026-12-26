<!-- en-source: docs/09-面试题/06-ML基础设施与Serving/16.调试流程.md sha256:1fb91b35481c13465844da7b3245dd6293675ed440d5fe570f4e08e6b29332a6 -->
# Your training code compiles and runs, but the loss stays flat. Walk me through your debugging workflow.


> Key point in one line: the focus is on your troubleshooting process, not a laundry list of bugs. Start with one decisive bisection experiment: try to overfit a single batch containing only 8 samples.
> - If the loss drops to near 0: the update path itself is fine, and the problem is in the data, scale, or the learning-rate schedule;
> - If the loss stays flat: the bug is in the compute path (a broken computation graph, frozen parameters, AMP loss scaling skipping every update step, or a mask bug).
> Also read the flat loss value: if the loss holds steady at $\ln(\text{vocab size})$, the model is outputting a uniform distribution, which points at the forward compute path.

## How to approach it
What the interviewer is probing is your **troubleshooting process**: do you bisect the problem methodically, or dump twenty possible bugs at once?
First split the problem space. A flat loss has only three root causes:
1. No learning signal reaches the weights;
2. The weights are not being updated at all;
3. The data/labels themselves contain no usable signal.
Then run a sequence of cheap, high-information verification experiments in order.

> Step 2 takes 10 seconds and pins down which big category you are in; step 3 bisects what remains. If you get to step 5 without having run these two checks, you are just guessing.

![Debugging workflow](../../../../docs/09-面试题/06-ML基础设施与Serving/流程.png)

```mermaid
flowchart TD
    A[Loss stays flat] --> B{Try to overfit 8 samples?}
    B -->|Loss drops to near 0| C["Path is fine: suspect data, shuffle, masks, learning-rate scale"]
    B -->|Loss stays flat| D{Do the weights change?}
    D -->|No| E[Optimizer broken / requires_grad=False / LR=0]
    D -->|Yes| F{Gradient norm check}
    F -->|All gradients None| G["Graph is broken: .item() / .detach() / torch.no_grad()"]
    F -->|Tiny gradients, frequent skips| H[AMP loss-scale underflow skips the optimizer step]
```

## Strong reference answer
Start with one key judgment: is the loss flat at a suspicious value?
If the model outputs a uniform probability distribution over the vocabulary, the cross-entropy loss equals $\ln(\text{vocab size})$ exactly — a value worth committing to memory. For common vocab sizes:
- 32k vocab: 10.37
- 50k vocab: 10.82
- 128k vocab: 11.76
- 256k vocab: 12.45

So a 50k-vocab model stuck at roughly 10.8 is not “learning slowly” — the model has been outputting a uniform distribution the whole time: no signal ever reaches the output layer. The bug is in the compute path, not the data.
If it plateaus at a smaller value (say 4.2), the model learned something and then got stuck — a completely different troubleshooting path pointing at the learning-rate schedule, the LR hitting zero, or a loss plateau.
Before touching any code, compute the theoretical loss for a uniform prediction. This 10-second test immediately redirects your investigation and tells you which side of the flowchart you are on.

Next, run the checks in order, prioritizing the cheapest experiments with the strongest conclusions:
1. **Overfit a single batch**: take 8 samples and train on that batch repeatedly. A sane model + loss + optimizer drives the loss to near 0 within minutes. This one experiment bisects the entire problem space:
    - If it overfits: model structure and the update path are fine — look at the data, training scale, and scheduling;
    - If it cannot overfit: the bug is in the update path, and you can leave the dataset alone for now.
    > Note: when running this single-batch overfit test, **turn off dropout and all data augmentation**. Heavy dropout or aggressive augmentation can keep an otherwise healthy model from driving the loss on 8 samples to near 0, and you will misdiagnose it as a broken compute path. Run the overfit test in eval mode, and switch back to train mode once it passes.
2. **Check that the weights actually change**: record the norms of a few layers' parameters and compare across steps. This one check catches many classic failures:
    - The optimizer was created before the model moved to the device or before LoRA injection (it holds stale/empty parameter references)
    - Leftover code from a frozen-backbone experiment leaving some parameters at `requires_grad=False`
    - A misconfigured scheduler driving the learning rate to 0
    - Warmup configured in epochs instead of steps — a very common trap
3. **Check that gradients flow**: print per-layer gradient norms, for example:
```python
for n, p in model.named_parameters():
    if p.requires_grad:
        g = p.grad.norm().item() if p.grad is not None else None
        print(n, g)
```
    - Every gradient is `None`: the graph is broken (something in the forward path used `.detach()`, `.item()`, or `torch.no_grad()`, or the loss was computed from non-tensors)
    - Only the shallow layers have zero gradients: vanishing gradients, or a frozen module
    - All gradients are tiny: check AMP. Loss-scale underflow/NaN silently skips every optimizer update — a well-known culprit behind flat losses; GradScaler can log the skipped steps.
4. **Verify the loss computation**: mask bugs are the biggest disaster area:
    - `ignore_index` covers every token (padding mask inverted)
    - A causal LM with no shifted labels (it predicts the current token — the loss starts low and then plateaus)
    - A zero-size mask region, with the loss averaged over an empty mask
    - Logits and labels misaligned after a reshape
5. **Verify the data itself**: eyeball decoded batch samples:
    - Shuffle not working (every batch is identical)
    - Labels frozen, or labels and inputs shuffled out of alignment
    - The collator silently truncates and drops the answers
    If there is no mutual information between labels and inputs, this loss value is the theoretical optimum, and the model has already converged to it.
6. **Tune hyperparameters last**: LR too high/low (an LR that is too high often looks like a small early drop followed by a plateau), BN/initialization problems, or mismatched optimizer state when resuming from a checkpoint.

Extra checks for distributed training:
- Every process reads exactly the same data (a seed bug — the effective batch is only 1/N of nominal)
- Gradient sync silently broken (the model was never wrapped in DDP)
- `find_unused_parameters` masking a genuinely broken graph
- Only rank0 logs the loss while the other ranks' models have already diverged

> How to present it: narrate the first 3 steps as a 20-minute investigation; interviewers favor candidates whose plan has a termination condition.

## Follow-up questions interviewers often ask
- Q: A single batch overfits, but the loss is flat on the full dataset. What next?
  Answer: The update path is fine. Suspect the data (label noise, no usable signal, broken shuffle), model capacity, or learning-rate scale; keep verifying with a tiny clean subset and a small model.
- Q: This is production training, not local debugging — how do you monitor for AMP skipping updates?
  Answer: Alert on the optimizer-step skip rate and the update-norm/weight-norm ratio (healthy training sits around 1e-3); a flat gradient norm is the earliest signal.
- Q: What one line of logging would you add to every future training job?
  Answer: Print gradient norm, learning rate, and loss together at every step. With those three, most flat-loss problems can be localized straight from a dashboard.
- Q: The loss only goes flat after resuming from a checkpoint. Why?
  Answer: Optimizer/scheduler state was not saved or restored, LR warmup restarted from 0, or `strict=False` silently dropped mismatched keys when loading weights.

## Common mistakes
1. Listing failures without priorities: dumping twenty random bugs signals you will flail for a day; running the single-batch overfit test first signals you can localize fast.
2. Reaching for the learning rate first: the most instinctive move, but **a perfectly flat loss is almost never a learning-rate problem**.
3. Never looking at the data: in practice, half of all flat-loss bugs reveal label/mask problems the moment you inspect one decoded batch.
4. Missing the two silent classes — AMP loss scaling skipping updates, and an optimizer bound to dead parameters: in both, the code compiles and runs, the metrics look normal, and the model simply does not learn.

## Key takeaways
- A single-batch overfit test bisects the whole search space in minutes; **run it first, before you go check the dataset**
- Read the flat value: $\ln(\text{vocab size})$ means uniform output and a broken path — not a hyperparameter problem
- Log gradient norm, learning rate, and loss together at every step; combined, they localize most flat-loss problems straight from the dashboard


One more note on the **single-batch overfit test**: turn off dropout and all data augmentation while running it. With a high dropout rate or overly aggressive augmentation, even a model whose pipeline is perfectly healthy cannot drive the loss on those 8 samples to near 0 — and you will misread that as a broken network. Run the overfit check in eval mode, and switch back to train mode once it passes.
