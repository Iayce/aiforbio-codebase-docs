# [项目名称] — 数据与 Pipeline

> 模板：端到端实例按 [dataflow-worked-example.md](../dataflow-worked-example.md)。

---

## 数据集清单

| 名称 | 来源 | 格式 | 代码入口 | 许可/引用 |
|------|------|------|----------|-----------|
| … | … | … | `src/.../dataset.py` | … |

## 预处理与特征化

| 步骤 | 输入 → 输出 | 参数 | 代码 |
|------|-------------|------|------|
| … | … | … | `path:line` |

## 训练数据流（若适用）

### Mini-batch 结构

| 字段 | shape / 类型 | 说明 |
|------|--------------|------|
| … | … | … |

### 训练 loop 摘要

1. DataLoader → …
2. forward → …
3. loss → …

详见 [MODEL_AND_MATH.md](./MODEL_AND_MATH.md)。

## 推理 / Design Pipeline 实例

### 场景设定

| 字段 | 值 |
|------|-----|
| 实例 | `example/.../xxx.yaml` |
| Protocol | `protein-anything` |

### 逐步追踪

| 阶段 | 模块 | 输入 | 输出 | 代码锚点 |
|------|------|------|------|----------|
| 1 | parse spec | yaml | 内部对象 | … |
| 2 | design | … | `.cif` / `.npz` | … |
| … | … | … | … | … |

```mermaid
flowchart LR
  YAML[design spec] --> Design[design step]
  Design --> IF[inverse fold]
  IF --> Fold[fold]
  Fold --> Filter[filter]
  Filter --> Rank[ranked designs]
```

### 输出目录结构

```
output/
├── intermediate_designs/
├── intermediate_designs_inverse_folded/
└── final_ranked_designs/
```

（与 README/源码一致；每项 `[VERIFIED]`）

## Protocol / 配置差异

| Protocol | 适用场景 | 主要差异 |
|----------|----------|----------|
| … | … | … |

## 复现就绪度

- **可直接复现**：…
- **部分复现**：…
- **代码未说明**：…

## 相关文档

- [科学概览](./SCIENTIFIC_OVERVIEW.md)
- [运行手册](./RUNBOOK.md)
