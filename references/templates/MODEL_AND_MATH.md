# [项目名称] — 模型与数学

> 模板：每个公式/损失按 [math-code-mapping-guide.md](../math-code-mapping-guide.md) 填写。

---

## 模型总览

| 组件 | 源文件 | 职责 | 论文/Fig |
|------|--------|------|----------|
| … | `src/.../model.py` | … | Fig.2 |

```mermaid
graph LR
  Input[输入特征] --> Encoder[Encoder]
  Encoder --> Head[Task Head]
  Head --> Output[输出]
```

## 核心公式与损失

### [主损失名称]

**数学形式**

$$
\mathcal{L}_{\text{main}} = \ldots
$$

**符号表**

| 符号 | 含义 | 代码变量 | shape |
|------|------|----------|-------|
| … | … | … | … |

**代码锚点** `[VERIFIED]`

- `src/.../loss.py:LINE`

**论文对应**：Methods §… / 未知则 `[UNKNOWN]`

---

### [辅助损失 / scoring]

（至少 2 个核心项；纯 inference 库可写 ranking score）

---

## 训练目标汇总

| 项 | 权重 | 代码位置 | 说明 |
|----|------|----------|------|
| … | … | … | … |

## 推理 vs 训练差异

- dropout / EMA / 采样步数 / 是否 inverse fold …

## 设计决策（代码背后的故事）

1. **…** — 为何不用 … `[VERIFIED: path:line]`
2. …
3. …

## 相关文档

- [科学概览](./SCIENTIFIC_OVERVIEW.md)
- [数据与 Pipeline](./DATA_AND_PIPELINE.md)
