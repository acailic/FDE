<!-- English edition of the FDE knowledge base — translation guide.
     Hand-written rules and glossary. Generated files (en/_sidebar.md, en/MAP.md) must not be edited by hand. -->

# English edition — translation guide

This directory holds the English edition of the FDE (Forward Deployed Engineer) knowledge base. The Chinese original at the repository root is the source of truth: **every file here mirrors one Chinese file one-to-one**. [MAP.md](MAP.md) lists every pair, its English title and its status.

## Scope

In scope for translation (the repository's own content): getting started (`00`), the role (`01`), delivery methodology (`02`), AI in production (`03`), interviews (`04`), skill building (`05`), industry cases (`06`), the toolbox (`08`), interview questions (`09`), concept courses (`10`), templates, the README and the cover page.

Not translated — third-party material that the repository's MIT licence does not cover: `07` digests of English-language articles, `11` notes from an external course, `12`–`13` archived WeChat articles, `14` Palantir documentation (its `en/` folder already holds the English originals), `15` notes from a paid newsletter series. Links pointing there lead to the Chinese originals.

## Rules for translating a file

1. **One-to-one structure.** Same headings (levels, order, numbering), paragraphs, list items, table rows and cells, blockquotes, code fences (same tag, same line count), images, and links in the same order. Never merge, split, add or drop a section, row, bullet or link. Never add translator's notes.
2. **Translate the meaning, not the words.** Natural, professional American English for software and AI engineers: clear, direct, concise, in the author's practical plainspoken tone. No stiff literal renderings, no summarizing, no new explanations.
3. **Leave untouched, byte for byte:** link targets (URLs, paths, `#anchors`, `?id=`), image paths, file and folder names inside paths, code identifiers, version numbers, numbers, units, emoji, HTML tags, LaTeX math. Chinese characters inside paths and URLs stay. (A script rewrites targets afterwards: links to translated documents point to the English file, links to documents outside this edition keep pointing to the Chinese original — you never do this yourself.)
4. **Link text is prose:** translate it, even when the target is a Chinese-only page.
5. **Code blocks:** translate comments and docstrings. Translate a Chinese string literal only when it is display text in an example (UI labels, sample messages); otherwise leave literals alone. Everything else stays identical, line for line, with the same indentation. JSON/YAML: translate display values, keep keys. ASCII and box diagrams (`text` or untagged blocks): translate the labels and **re-pad so every border stays closed** — when an English label is wider than the Chinese one, wrap it onto a continuation line inside the box or widen the whole box; a detached closing bar is a defect.
6. **Mermaid:** translate only human-language labels (text inside `"…"`, `[…]`, `(…)` or edge labels). Keep node ids, arrows, `subgraph`/`end`, style lines and the line structure unchanged.
7. **Terminology:** follow the glossary below consistently. Keep product and company names as they are (Palantir, Foundry, AIP, Workshop, Ontology, OpenAI, Anthropic, GCP, Snowflake, Databricks, vLLM, SGLang). Acronyms stay acronyms (RAG, HITL, POC, SSO, RBAC). When the Chinese adds an English gloss in parentheses, the gloss becomes the term itself — do not write “RAG (retrieval-augmented generation)” unless the source defines it there.
8. **Chinese-specific references.** For a transliterated personal name use the person's real Latin name if it is clear who is meant, otherwise pinyin. Keep a Chinese proper noun only when it *is* the name of something (a WeChat account, a Chinese product): give an English rendering and the Chinese in parentheses at first mention. Nothing else may remain in Chinese: after translation the file has no Chinese characters outside code blocks, link targets and the titles of Chinese-language sources in the references section.
9. **Punctuation and typography.** ASCII English punctuation only — never full-width `，。：；？！（）`. Use curly quotes “ ” when the source uses them, otherwise straight quotes. Sentence case for headings, unless the heading is a proper name. Keep heading numbering exactly. No spaces copied from Chinese typography around Latin terms.
10. **Tables.** Same number of columns; empty cells stay empty; keep `**bold**` and inline code in cells; escape a literal pipe as `\|`.
11. **Template placeholders.** `【指标】` → `[metric]`, `「…」` → `[…]`, `（注意合规）` → `(mind compliance)`: translate the words, use ASCII brackets.
12. **Numbers, dates, units:** keep every number, percentage, version and unit exactly; write dates the way the context suggests (`2026-03`, `March 2026`).
13. **Interview question documents** (`09`): the H1 is the question — translate it as a natural interview question. Use the recurring labels below.
14. **The references section** `## 参考与来源` becomes `## References and sources`. URLs stay verbatim. Translate source titles unless the source itself is Chinese-language (then keep the Chinese title followed by an English rendering in brackets). “原创综述” → “Original synthesis”, “原创内容” → “Original content”.
15. **Emphasis and callouts:** keep `**bold**`, blockquotes and emoji markers (⚠️ ✅ ❌) where they are and translate the label after them (`⚠️ 重点：` → `⚠️ Key point:`).
16. **The output file:** UTF-8, LF line endings, starting directly with the translated H1 line (no front matter, no added title or comment), ending with a single newline. The pipeline later adds a one-line provenance comment above the H1 — never add it yourself.
17. **Enumerations stay complete.** When the source lists variants, synonyms or alternatives (「高分参考答案 / 优质回答参考」), render every member (“strong reference answers / good example answers”). Never collapse a list of alternatives into one item, and keep qualifiers such as 前沿 (frontier, cutting-edge).
18. **Angle brackets in running text.** A placeholder such as `<人名_1>` or `<这里放汇总内容>` is harmless in Chinese, because an HTML tag name cannot start with a Chinese character. Its translation (`<PERSON_1>`, `<the summary goes here>`) **would be parsed as an HTML tag and vanish from the rendered page**. Unless the source already shows the token in inline code, write it in inline code in the translation (`` `<PERSON_1>` ``); when it is an ordinary phrase rather than a literal token, you may drop the angle brackets instead. Never leave a bare `<word …>` in prose.
19. **Dollar signs.** The site renders math with KaTeX, and any two unescaped `$` in one paragraph are typeset as a formula — “about $3,000 per day, or $1–3 million” loses its dollar signs. Write currency amounts with an escaped dollar sign: `\$3,000` (it displays as `$3,000`), or write “USD 3,000”. Inside fenced or inline code keep `$` exactly as it is. Real math (`$x^2$`, `$$…$$`) follows the source unchanged.
20. **Scaled numbers (万 / 亿).** Convert, never drop the unit: 万 = 10,000 and 亿 = 100,000,000. 3.2万 → 32,000 (32k); 27.5亿 → 2.75 billion (2,750 million); 2.5亿 → 250 million; 25亿 → 2.5 billion. When the source shows an arithmetic check (5万 × 10 × 5.5k ≈ 27.5亿), the English numbers must satisfy it.

## How a file is produced (for reviewers and maintainers)

1. A translator writes the English file as described above, with link targets verbatim.
2. A deterministic QA script checks structural parity with the source (headings, tables, lists, code blocks, images, link count, leftover Chinese).
3. A relinker then adds the provenance comment on line 1 — `<!-- en-source: <Chinese path> sha256:<hash of the source> -->` — and rewrites every link target: translated documents get their English path, documents outside this edition keep their Chinese path, anchors are mapped by heading position. It is idempotent and re-runs over the whole tree whenever new files arrive.
4. The sidebar and the path map are generated from the Chinese sidebar and the path map file.

## Recurring headings and labels

| Chinese | English |
| --- | --- |
| 参考与来源 / 参考资料 | References and sources |
| 原创综述 / 原创内容 | Original synthesis / Original content |
| 直觉讲解 | Intuition |
| 工作示例 | Worked example |
| 面试常问取舍 | Trade-offs interviewers ask about |
| FDE 现场怎么用 | How FDEs use this in the field |
| 与本库其他篇的链接 | Related notes in this knowledge base |
| 深入 | Going deeper |
| 课堂小结 / 小结 / 核心要点总结 | Recap / Key takeaways |
| 示意图 / 原图中文复刻示意图 | Diagram / Diagram (redrawn) |
| 解题思路 | How to approach it |
| 高质量参考答案 / 参考答案 | Strong reference answer / Reference answer |
| 面试官后续追问与标准答案 | Follow-up questions and model answers |
| 追问表 | Follow-up questions |
| 常见错误 / 常见误区 | Common mistakes / Common misconceptions |
| 工程落地实操方案 | Putting it into production |
| 简短总结 | In short |
| 重点 | Key point |
| 读完马上做 | Do this right after reading |
| 精华摘要 / 重点内容 / 可操作清单 | Key takeaways / Main points / Action checklist |
| 技术重点 / 技术难点 | Technical highlights / Technical challenges |
| 注意事项与工程经验 | Caveats and engineering lessons |
| 相关技术资料 | Related material |

## Glossary

| Chinese | English | Notes |
| --- | --- | --- |
| FDE / 前线部署工程师 | FDE / Forward Deployed Engineer | never “front-line” |
| FDSE / 前线部署软件工程师 | FDSE / Forward Deployed Software Engineer | Palantir's title |
| 应用 AI 工程师 | Applied AI Engineer | Anthropic and similar |
| 产品研发工程师 / SWE | Software Engineer (SWE) | |
| 售前 / 解决方案工程师 | Sales Engineer / Solutions Engineer (SE) | |
| 解决方案架构师 | Solutions Architect (SA) | |
| 客户成功 | Customer Success | |
| 干系人 | stakeholder | |
| 客户内部支持者 | champion (inside the customer) | |
| 发现 / 设计 / 部署 / 复盘 | Discover / Design / Deploy / Review | the four stages |
| 交付 | delivery | |
| 交付方法论 | delivery methodology | |
| 落地 | implemented in production / real-world implementation | “AI 落地” → “AI in production” |
| 上线 | go-live / launch | |
| 生产 / 生产环境 | production / production environment | |
| 生产化 | productionization (getting it production-ready) | |
| 概念验证 / POC | proof of concept (POC) | |
| 试点 | pilot | |
| 最小可用产品 | MVP | |
| 问题拆解 | decomposition | also the interview round |
| 问题陈述 | problem statement | |
| 分阶段推广 | phased rollout | |
| 运维手册 | runbook | |
| 交接 | handoff | |
| 发现访谈 | discovery interview | |
| 现场勘察 | site survey | |
| 验收表 | acceptance form | |
| Go-Live 检查表 | go-live checklist | |
| 周报 / 高管周报 | weekly report / executive weekly report | |
| 决策备忘录 | decision memo | |
| 气隙 | air-gapped | |
| 战术边缘 | tactical edge | |
| 私有连接 | private link / private connectivity | |
| 单点登录 / SSO | single sign-on (SSO) | |
| 权限模型 | permission model | |
| 变更管理 | change management | |
| 产品化 | productization (turning a solution into a product) | |
| 客户成果 | customer outcomes | |
| 反模式 / 踩坑 | anti-patterns / pitfalls | |
| 白话 | plain-language | |
| 手艺 | craft | |
| 面试 / 面试官 / 候选人 | interview / interviewer / candidate | |
| 操练 / 模拟操练 | drill / mock exercise | |
| 题库 | question bank | |
| 备面 | interview preparation | |
| 行为面 / STAR | behavioral interview / STAR | |
| 大语言模型 / LLM | large language model (LLM) | |
| 提示词 / 提示工程 | prompt / prompt engineering | |
| 词元 / 分词 | token / tokenization | |
| 上下文窗口 | context window | |
| 幻觉 | hallucination | |
| 检索增强生成 / RAG | retrieval-augmented generation (RAG) | |
| 嵌入 / 向量 | embedding / vector | |
| 文档切片 / 切片 | chunking / chunk | |
| 重排序 | reranking | |
| 智能体 / 多智能体 | agent / multi-agent | |
| 工具调用 / 函数调用 | tool calling / function calling | |
| 工作流 | workflow | |
| 微调 | fine-tuning | |
| 评测 / 评测集 | evaluation (eval) / eval set | |
| 黄金集 | golden set | |
| 评分量规 | rubric | |
| 护栏 | guardrails | |
| 人机回环 / HITL | human-in-the-loop (HITL) | |
| 证据锚定 | grounding | |
| 提示注入 | prompt injection | |
| 越狱 | jailbreak | |
| 幻觉缓解 | hallucination mitigation | |
| 本体 / 对象类型 / 链接类型 / 动作 | ontology / object type / link type / action | Palantir Ontology terms |
| 数据管道 / 管道 | data pipeline / pipeline | |
| 推理 / 训练 / 服务 | inference / training / serving | |
| 延迟 / 吞吐 / 成本 | latency / throughput / cost | |
| 可观测性 / 监控 | observability / monitoring | |
| 知识库 | knowledge base | |
| 概念篇 / 概念课程 | concept note / concept course | |
| 学习路径 | learning path | |
| 转岗者 / 零基础 | career changers / beginners | |
| 术语表 | glossary | |
| 扩展阅读 | further reading | |
| 行业案例 | industry case | |
| 工具箱 / 清单 / 模板 | toolbox / checklist / template | |
| 取舍 | trade-offs | |
| 面试题 | interview questions | |
| 客户面 | client-facing | |
| 编码 / 工程手艺 | coding / engineering craft | |
| 第一性原理 | first principles | |
