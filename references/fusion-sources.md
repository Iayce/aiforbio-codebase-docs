# 融合来源（SkillsMP / GitHub 快照）

本 skill 在 `_sources/_snapshots/` 保留源 `SKILL.md` 副本，融合时抽取**工作流与写作规范**，不复制冗余脚本或多格式导出管线。

| 源 Skill | 作者 | 快照目录 | 融合要点 |
|----------|------|----------|----------|
| codebase-handoff-documenter-v5 | harshavardhanbailur-kissht | `codebase-handoff-documenter-v5/` | 置信度标签（VERIFIED/INFERRED/UNKNOWN）、证据链、ADR-lite「代码背后的故事」；**不**默认 PDF/HTML/IDE JSON |
| documentation | aldoawp | `documentation/` | orientation-first、`SCIENTIFIC_OVERVIEW.md` 骨架、Mermaid、领域词汇表、禁止逐函数枚举 |
| repo-cartographer | copperlang2007 | `repo-cartographer/` | 文件:行号证据、brownfield doc drift、专家级结构；GitHub 源仓可能私有，以 SkillsMP 描述 + 快照补全 |
| malky-docs-generator | mmacphail | `malky-docs-generator/` | **反模式**：禁止默认 19 文件；保留「读代码再写、禁止臆造、相对链接」 |
| doc-authoring | mohammaddaoudfarooqi | `doc-authoring/` | Greenfield/brownfield 路由、Phase 0 仓库画像、drift detection、Diátaxis 类型纯度 |
| explain-codebase | fabianmagrini | `explain-codebase/` | **inline** 模式：内联解释、不写文件 |
| research-codebase | henrico813 | `research-codebase/` | **research** 模式：只读文档员、并行子 agent、`file:line` 引用、禁止 refactor 建议 |
| code-comment-generator | ArabelaTso | `code-comment-generator/` | **annotate** 模式：匹配现有 docstring 风格、仅核心模块 |

**主证据引擎**：目标仓库源码 + README + `pyproject.toml` / configs；论文对照时用 `aiforbio-paper-reading`。

**默认产出**：固定 4 份中文 Markdown（见 `references/templates/`），非 Diátaxis 全树。
