# aiforbio-codebase-docs

为 **AI for Science / 生物医学 ML** 代码库生成高切度中文文档的 Cursor Agent Skill。默认只产出 **4 份 Markdown**，重点覆盖数学、训练、数据流、数据集与 pipeline（如 [boltzgen](https://github.com/HannesStark/boltzgen)）。

## 安装到 Cursor

本 skill 位于工作区根目录，**不在**默认的 `~/.cursor/skills/` 路径。任选其一启用：

### 方式 A：符号链接（推荐）

```bash
ln -sf /Users/shengjiexu/skillscreate-workkplace/aiforbio-codebase-docs \
  ~/.cursor/skills/aiforbio-codebase-docs
```

重启 Cursor 或重新加载窗口后，Agent 可从 skill 列表发现 `aiforbio-codebase-docs`。

### 方式 B：复制到个人 skills 目录

```bash
cp -R /Users/shengjiexu/skillscreate-workkplace/aiforbio-codebase-docs \
  ~/.cursor/skills/aiforbio-codebase-docs
```

### 方式 C：项目级 skill

若希望在某个科研仓库内共享，复制到该仓库：

```bash
mkdir -p /path/to/your-repo/.cursor/skills
cp -R /Users/shengjiexu/skillscreate-workkplace/aiforbio-codebase-docs \
  /path/to/your-repo/.cursor/skills/
```

## 使用方式

在 Cursor Agent 对话中说明意图即可，无需背诵 skill 名：

| 说法 | 模式 | 产出 |
|------|------|------|
| 「这段代码干什么」 | inline | 聊天回答 |
| 「训练 loop 怎么串起来的」 | research | 调研报告或聊天 |
| 「给 boltzgen 写文档」 | docgen | `docs/` 下 4 文件 |
| 「给 loss 模块补 docstring」 | annotate | 代码注释 |

也可显式：`使用 aiforbio-codebase-docs 对 /path/to/repo 做 docgen`。

## 默认产出文件

```
docs/
├── SCIENTIFIC_OVERVIEW.md   # 架构、词汇、pipeline 鸟瞰
├── MODEL_AND_MATH.md        # 模型、公式、损失、ADR-lite
├── DATA_AND_PIPELINE.md     # 数据集、数据流 walkthrough
└── RUNBOOK.md               # 安装、命令、排错、drift 清单
```

## 目录结构

```
aiforbio-codebase-docs/
├── SKILL.md                 # Agent 主指令
├── README.md                # 本文件
├── references/
│   ├── fusion-sources.md
│   ├── repo-discovery-checklist.md
│   ├── math-code-mapping-guide.md
│   ├── dataflow-worked-example.md
│   ├── drift-detection-lite.md
│   └── templates/           # 4 文档骨架
└── _sources/_snapshots/      # 8 个源 skill 快照
```

## boltzgen 验收步骤

1. 克隆仓库：

```bash
git clone --depth 1 https://github.com/HannesStark/boltzgen.git /tmp/boltzgen
```

2. 在 Cursor 中打开 `/tmp/boltzgen`，触发 docgen：

   > 使用 aiforbio-codebase-docs 为当前仓库生成 docs，关注 design pipeline 与 protocol。

3. 检查：

   - [ ] 仅 4 个主文件在 `docs/`（无 19 文件 Diátaxis 树）
   - [ ] `RUNBOOK.md` 中 `boltzgen run` 与 README 一致
   - [ ] `DATA_AND_PIPELINE.md` 含 `intermediate_designs/` 等目录名
   - [ ] `MODEL_AND_MATH.md` 含 ≥2 个带 `src/...` 锚点的 loss/score 说明
   - [ ] 中文为主，术语保留英文

## 融合来源

见 [references/fusion-sources.md](references/fusion-sources.md)：

codebase-handoff-documenter-v5、documentation、repo-cartographer、malky-docs-generator、doc-authoring、explain-codebase、research-codebase、code-comment-generator。

## 协作 skill

- 论文精读：`aiforbio-paper-reading`
- PDF 转换：`mineru` / `paperdown2md`
