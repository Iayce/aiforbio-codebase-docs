# 端到端数据流实例指南（代码库文档版）

> 改编自 `aiforbio-paper-reading` 的 dataflow-worked-example；用于 `docs/DATA_AND_PIPELINE.md`。

## 目标

读者能追踪 **一个具体样本** 从输入 spec/原始数据 → 中间 tensor/文件 → 最终 metrics/结构，每步有 **格式、shape（若适用）、代码位置**。

## 实例选择

1. 优先：`example/` 下官方 yaml、cif、notebook 中的 case
2. 其次：README「Quick start」命令对应的输入输出
3. 合成：须标注 **「合成示例（仓库未给出具体 ID）」**

## 必含小节（写入 DATA_AND_PIPELINE.md）

### 场景设定

| 字段 | 内容 |
|------|------|
| 任务 | 训练 / 推理 / design pipeline |
| 实例 | 如 `example/vanilla_protein/1g13prot.yaml` |
| Protocol | 如 `protein-anything` |

### 输入示例

表格：字段 | 值 | 说明；必要时贴 yaml/cif 片段（≤15 行）。

### 预处理链（若有）

| 步骤 | 操作 | 输入 → 输出 | 代码 | 参数 |
|------|------|-------------|------|------|

### 训练 mini-batch（若仓库含训练）

- batch 字段名与张量 shape
- loss 聚合方式
- 链到 MODEL_AND_MATH 中的公式编号

### 推理 / design pipeline（必写）

| 阶段 | 模块 | 输入 | 输出 | 代码锚点 |
|------|------|------|------|----------|

用 mermaid `flowchart LR` 补充整体流向。

### 输出解读

- 文件树（如 `intermediate_designs/`, `final_ranked_designs/`）
- 关键 metrics CSV 列含义
- 生物学/科学含义 2–3 句

### 复现就绪度

- 可直接复现 / 部分复现 / 代码未说明（3–5 bullet）

## 质量自检

- [ ] ≥5 个流水线步骤
- [ ] 每步有 `path` 或 `path:line`
- [ ] 至少一步解释科学含义（非仅路径名）
- [ ] 合成数据已标注
