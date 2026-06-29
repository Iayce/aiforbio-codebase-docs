---
name: aiforbio-codebase-docs
description: >
  为 AI for Science / 生物医学 ML 代码库生成高切度中文文档（默认 4 份 Markdown），
  重点覆盖模型与数学、训练、数据流、数据集与 pipeline（如 boltzgen 式 design→fold→filter）。
  融合 codebase-handoff-documenter、documentation、repo-cartographer、malky-docs-generator、
  doc-authoring、explain-codebase、research-codebase、code-comment-generator。
  触发：文档化代码库、document this codebase、解释架构、模型训练流程、数据流、数据集、
  科研代码 onboarding、代码背后的故事、doc drift、补 docstring、boltzgen 式 pipeline。
  不适用：纯 Web/API 集成 handoff、营销文案、默认 19 份 Diátaxis 全树、HTML/PDF 除非用户明确要求。
---

# AI for Science 代码库文档

面向 **AI for Bio / 计算生物学 / 结构预测 / 药物设计** 等科研代码库。默认产出 **4 份中文 Markdown**，而非大量零散文档。

完整融合来源见 [references/fusion-sources.md](references/fusion-sources.md)。

## 适用 / 不适用

**适用**

- 本地路径或 GitHub 上的 Python/PyTorch/JAX 科研仓库
- 用户要理解：**数学与损失、训练 loop、数据集、推理 pipeline、配置 protocol**
- Brownfield：已有 README/docs，需要 refresh 或 drift 审计
- 快速 inline 解释某目录/文件/函数

**不适用**

- 纯后端 API → 前端 handoff 文档
- 营销/博客/与代码无关的设计文档
- 默认生成 19 份 Diátaxis 树（malky-docs-generator 反模式）
- 正式 peer review → 用 `peer-review`
- 读论文写 record → 用 `aiforbio-paper-reading`

---

## 模式路由

用户未指定模式时，按下列规则选择：

| 用户意图 | 模式 | 产出 |
|----------|------|------|
| 「这段/这个目录干什么」「what does this do」 | **inline** | 聊天内回答，**不写文件** |
| 「训练 loop 怎么串」「损失在哪算」等深度问题 | **research** | `docs/research/<topic>.md` 或仅聊天（用户未要求写文件则聊天） |
| 「给这个 repo 写文档」「document codebase」 | **docgen**（默认） | 固定 4 文件（见下） |
| 「给 model/loss 补 docstring」 | **annotate** | 原地编辑代码注释，不扩文档集 |

Brownfield（`docs/` 或长篇 README 已存在）：走 **doc refresh**——先 Audit + Drift，**只改受影响章节**，禁止无差别覆盖。

---

## docgen 默认产出（固定 4 文件）

写入目标仓库的 `docs/`（用户指定路径时从其目录）：

| 文件 | 主类型 | 模板 |
|------|--------|------|
| `SCIENTIFIC_OVERVIEW.md` | 解释 + 入门 | [templates/SCIENTIFIC_OVERVIEW.md](references/templates/SCIENTIFIC_OVERVIEW.md) |
| `MODEL_AND_MATH.md` | 解释 + 参考 | [templates/MODEL_AND_MATH.md](references/templates/MODEL_AND_MATH.md) |
| `DATA_AND_PIPELINE.md` | 参考 + 数据流叙事 | [templates/DATA_AND_PIPELINE.md](references/templates/DATA_AND_PIPELINE.md) |
| `RUNBOOK.md` | 实操 how-to | [templates/RUNBOOK.md](references/templates/RUNBOOK.md) |

**禁止**在未获用户明确要求时额外生成：OpenAPI、ADR 目录、HTML/PDF、第 5+ 份 markdown 树。

工作目录（可选）：`.aiforbio-docs/run-<timestamp>/profile.json` 存仓库画像，不单独交付给用户。

---

## inline 模式（explain-codebase）

1. 确定目标：GitHub URL / 本地路径 / 单文件 / 符号名（Grep 定位）
2. 读 README、manifest、目标文件；**不臆造意图**
3. 按深度输出（见 explain-codebase 源 skill）：
   - 全库：目的、架构一段、关键技术栈、如何运行
   - 目录：职责 + 在项目中的位置
   - 文件/函数：做什么、签名、非显然行为
4. **不写任何文档文件**；若用户要完整文档，切换到 docgen

---

## research 模式（research-codebase）

**只读文档员**：描述代码**现状**，不提议 refactor、不批评实现。

1. 用户若点名文件，**先全文 Read**（不用 limit/offset），再 spawn 子任务
2. 分解问题 → TodoWrite → 并行 Task（locator / analyzer）
3. 综合 findings，附 `path/to/file:line` 引用
4. 输出：
   - 用户要文件 → `docs/research/<kebab-topic>.md`
   - 否则 → 聊天摘要 + 关键引用

模板结构：

```markdown
# Research: [主题]
**日期**: YYYY-MM-DD
## 问题
## 摘要
## 发现
### [组件]
- 证据 `path:line`
## 代码引用
## 待澄清
```

---

## annotate 模式（code-comment-generator）

1. 先 Grep/Read 同目录现有 docstring，**匹配风格**（Google / NumPy / 项目惯例）
2. 仅用户指定的模块：model、loss、dataset、trainer、pipeline step
3. 解释 **why**，复杂逻辑加 inline；不注释 `i++` 类废话
4. **不**顺带生成 docs/ 文件

---

## docgen 工作流

```text
Phase 0 Intake → Phase 1 发现 → Phase 2 深读 → Phase 3 写 4 文档 → Phase 4 验证
```

### Phase 0 — Intake

收集（已有则跳过）：

| 字段 | 用途 |
|------|------|
| 仓库路径 / URL | 分析根 |
| 关联论文 / README | 科学语境 |
| 关注点 | 训练 / 推理 / 数据 / 数学（决定篇幅分配） |
| Brownfield? | 是否先 drift 审计 |

### Phase 1 — AI4S 仓库发现

并行 Glob/Grep/Read，清单见 [references/repo-discovery-checklist.md](references/repo-discovery-checklist.md)。

产出 mental model（可写 `profile.json`）：

- 语言、框架（PyTorch Lightning / Hydra / 纯 argparse）
- CLI 入口、`pyproject.toml` scripts
- 模型 / loss / data / pipeline / configs 路径
- 已有文档与明显缺口

**硬规则**（malky + doc-authoring）：

- **读再写**；找不到的事实 **省略** 或标 `[TODO: 代码中未找到]`
- 不复制 README 全文；用相对链接指向 README

### Phase 2 — 并行深读

对 Phase 1 标记的 **关键文件全文阅读**：

- 训练：`train*.py`, `*trainer*`, `*lightning*`
- 模型：`model*.py`, `modules/`
- 损失：`loss*.py`
- 数据：`dataset*.py`, `data*.py`, `collate`
- Pipeline：`pipeline*.py`, `steps.yaml`, CLI `run` 子命令
- 配置：`configs/`, `*.yaml`, `protocol`

子 agent 只做 **documentarian**（henrico813）：记录 what/where/how，不给改进建议。

### Phase 3 — 分步写入 4 文档

**顺序**：OVERVIEW → MODEL_AND_MATH → DATA_AND_PIPELINE → RUNBOOK。

**语言**：中文为主；术语首次给英文（如 binder、inverse folding、protocol）。

**证据**（repo-cartographer + handoff v5）：

- 每个非显然结论附 `` `path/to/file` `` 或 `` `path:line` ``
- 置信度标签：`[VERIFIED]` / `[INFERRED]` / `[UNKNOWN]`

**数学**（MODEL_AND_MATH）：按 [references/math-code-mapping-guide.md](references/math-code-mapping-guide.md) 写符号表、推导步骤、代码锚点。

**数据流**（DATA_AND_PIPELINE）：至少 **一个** 端到端实例，按 [references/dataflow-worked-example.md](references/dataflow-worked-example.md)；合成样本须标注。

**Mermaid**：OVERVIEW 与 DATA 各至少 1 图；`graph TB` / `flowchart LR` / `sequenceDiagram`。

**ADR-lite**：MODEL 或 OVERVIEW 中记录 **≥3 个** 非显然设计决策（若无则写「未发现需单独 ADR 的决策」）。

Brownfield：对照 [references/drift-detection-lite.md](references/drift-detection-lite.md)，只更新漂移章节。

### Phase 4 — 验证

- [ ] 恰好 4 个主文档（或 brownfield 下仅 delta）
- [ ] 命令、路径、protocol 名与源码/`--help` 一致
- [ ] MODEL 含 ≥2 个带代码锚点的公式或 loss 说明（纯 inference 库可改为 scoring 函数）
- [ ] DATA 含 ≥5 步流水线 + shape/格式变化
- [ ] 4 文件互相相对链接
- [ ] 无混写：RUNBOOK 不长篇推导公式；MODEL 不逐步教程式安装

完成后向用户汇报：`docs/` 路径 + 3–5 条要点 + 待确认 `[TODO]`。

---

## 置信度标签

| 标签 | 含义 |
|------|------|
| `[VERIFIED]` | 源码 + 测试/文档一致 |
| `[INFERRED]` | 从命名/结构推断，无显式注释 |
| `[UNKNOWN]` | 无法从仓库确定 |

---

## 反模式（禁止）

1. 默认生成 19 份 Diátaxis 或完整 API 参考树
2. 枚举每个函数/CLI  flag 而不解释科学目的
3. 无证据的「应该是为了性能/可扩展性」
4. Brownfield 无确认整库覆盖 `docs/`
5. research/inline 模式下主动 refactor
6. 捏造数据集路径、超参、论文数字
7. 把 Web 服务架构模板套用到纯 offline ML pipeline

---

## 协作 skill

| 场景 | Skill |
|------|-------|
| 论文 ↔ 代码对照精读 | `aiforbio-paper-reading` |
| PDF → Markdown | `mineru` / `paperdown2md` |
| 代码图/依赖（若安装 MCP） | `user-codegraph` |

---

## 参考文件索引

| 文件 | 用途 |
|------|------|
| [fusion-sources.md](references/fusion-sources.md) | 8 源融合映射 |
| [repo-discovery-checklist.md](references/repo-discovery-checklist.md) | Phase 1 扫描 |
| [math-code-mapping-guide.md](references/math-code-mapping-guide.md) | 公式 ↔ 代码 |
| [dataflow-worked-example.md](references/dataflow-worked-example.md) | 端到端实例 |
| [drift-detection-lite.md](references/drift-detection-lite.md) | Brownfield 漂移 |
| [templates/](references/templates/) | 4 文档骨架 |
