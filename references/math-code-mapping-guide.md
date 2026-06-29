# 公式 ↔ 代码 ↔ 论文 映射指南

用于撰写 `docs/MODEL_AND_MATH.md`。对齐 `aiforbio-paper-reading` 的公式深读，但锚定在**仓库源码**而非论文 PDF。

## 每个核心公式/损失的标准块

```markdown
### [名称]（Eq.N / Fig.M）

**数学形式**

$$
\mathcal{L} = \ldots
$$

**符号表**

| 符号 | 含义 | 代码中变量名 | 形状/类型 |
|------|------|--------------|-----------|
| $x$ | … | `batch["coords"]` | `(B, L, 3)` |

**逐步推导（简要）**

1. …（原理一句）
2. …

**代码锚点** `[VERIFIED]`

- 定义：`src/.../loss.py:120-145`
- 调用：`src/.../train.py:88`（在 backward 前聚合）

**论文对应**

- Methods §X / Fig.Y（若 README 或 docstring 有引用；否则 `[UNKNOWN]`）
```

## 优先级（先写这些）

1. 主任务损失（design / binding / diffusion / flow matching 等）
2. 辅助 loss 项与权重系数
3. 关键 scoring / ranking 指标（filter 阶段）
4. 非显然的 reparameterization、mask、对称性处理

## 代码搜索策略

```text
Grep: loss, criterion, nll, mse, kl, diffusion, score, affinity
Grep: @torch.no_grad, forward(, compute_loss
Read: Lightning training_step / 自定义 train loop 全文
```

## 置信度

- 公式与代码变量一一对应 → `[VERIFIED]`
- 仅论文有式、代码是 black-box 调用 → 式 `[INFERRED]`，代码 `[VERIFIED]`
- 注释写「from paper」但无式 → 标 `[UNKNOWN]`，勿补全公式

## 常见 AI4S 模式

| 模式 | 文档要点 |
|------|----------|
| 扩散 / flow | noise schedule、时间步 $t$、predictor 输出含义 |
| 结构预测 | frame、pair representation、distogram 是否参与 loss |
| 序列设计 | inverse folding 是否固定 backbone |
| 结合亲和力 | 是否 separate head、单位（kcal/mol vs 无量纲 score） |

## 禁止

- 只贴公式不写代码行号
- 把 config 默认值写进公式而不标注来源
- 用训练时未使用的论文公式充数
