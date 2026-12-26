<!-- en-source: docs/10-概念课程/03-评测与ML基础/README.md sha256:a5d0800bcc0ba7b0da12e0eb229d2c1c98115ffa999e316b784fb30a2943b19d -->
# 03 · Evaluation and ML fundamentals

The concept track for FDE delivery and interviews: turning "looks good" into judgments that are measurable, regression-testable, and explainable. The content is original material written in Chinese, focused on intuition, trade-offs, and field usage; it can be read alongside `docs/03-AI落地`, `docs/02-交付方法论`, and `docs/05-能力补强`.

## How to read this track

1. Start with **06 golden datasets**, **12 offline vs online evaluation**, **08 LLM-as-Judge** — this is the triangle of delivery quality gates.
2. When you need to explain metrics to a customer, add **02 precision, recall, F1**, **07 calibration**, **09 evaluating RAG**, **24 faithfulness vs relevance**.
3. When training / fine-tuning decisions are involved, then read the optimization and generalization group (03–05, 15–22).
4. For go-live experiment design, see **10 AB/canary/shadow**, **11 Bandits**, **13 synthetic data**, **14 benchmark limitations**.

## Topic index

| # | File | One-liner |
|---|------|--------|
| 01 | [Information theory: entropy, cross-entropy, KL, perplexity](./01-entropy-cross-entropy-kl-perplexity.md) | read loss and perplexity in the language of information content |
| 02 | [Precision, recall, F1](./02-precision-recall-f1.md) | the basic yardstick for classification and extraction evaluation |
| 03 | [Gradient descent and the learning rate](./03-gradient-descent-and-learning-rate.md) | optimizer intuition and tuning pitfalls |
| 04 | [Bias-variance trade-off](./04-bias-variance-trade-off.md) | one lens for underfitting / overfitting |
| 05 | [Overfitting and regularization](./05-overfitting-and-regularization.md) | from L2 to early stopping to data-side regularization |
| 06 | [Golden datasets and eval sets](./06-golden-set-and-eval-set.md) | golden-set stratification, sizing, and quality gates |
| 07 | [Calibration and uncertainty](./07-calibration-and-uncertainty.md) | whether confidence scores can be trusted |
| 08 | [LLM-as-Judge](./08-llm-as-judge.md) | how to use and calibrate a model judge |
| 09 | [Evaluating RAG systems](./09-evaluating-rag-systems.md) | layered evaluation: retrieval / generation / end-to-end |
| 10 | [AB, canary, and shadow testing](./10-ab-canary-shadow-testing.md) | go-live experiments and risk isolation |
| 11 | [Multi-armed bandits](./11-multi-armed-bandits.md) | exploration-exploitation and online routing |
| 12 | [Offline vs online evaluation](./12-offline-vs-online-eval.md) | dual-loop evaluation and distribution drift |
| 13 | [Synthetic data generation](./13-synthetic-data-generation.md) | the value of synthetic data and the contamination risk |
| 14 | [Benchmarks and their limits](./14-benchmarks-and-their-limits.md) | public leaderboards are not customer success |
| 15 | [Catastrophic forgetting](./15-catastrophic-forgetting.md) | losing old capabilities in continual learning |
| 16 | [Loss functions](./16-loss-functions.md) | choosing a loss = choosing what you penalize |
| 17 | [Activation functions](./17-activation-functions.md) | how nonlinearity shapes learnable representations |
| 18 | [Batch vs layer normalization](./18-batch-vs-layer-normalization.md) | comparing training stabilization techniques |
| 19 | [Imbalanced data](./19-imbalanced-data.md) | rare classes and business cost sensitivity |
| 20 | [Neural network basics: perceptron to MLP](./20-neural-network-basics-perceptron-to-mlp.md) | from linear classification to multilayer perception |
| 21 | [Semi-supervised learning and self-training](./21-semi-supervised-and-self-training.md) | the scaling path when labels are scarce |
| 22 | [Convex and non-convex optimization](./22-convex-and-non-convex-optimization.md) | why deep networks can still be trained |
| 23 | [Computer vision: classification, detection, segmentation](./23-computer-vision-classification-detection-segmentation.md) | the three CV tasks and how their evaluation differs |
| 24 | [Faithfulness vs answer relevancy](./24-faithfulness-vs-answer-relevance.md) | the two orthogonal axes of RAG quality |

## Related notes in this knowledge base

- [Evals and guardrails](../../03-ai-in-production/eval-and-guardrails.md)
- [The dual loop of LLM evaluation](../../03-ai-in-production/llm-eval-double-loop.md)
- [RAG practice essentials](../../03-ai-in-production/rag-practice-essentials.md)
- [Productionization checklist](../../03-ai-in-production/productionization-checklist.md)
- [POC to production](../../02-delivery-methodology/poc-to-production.md)
