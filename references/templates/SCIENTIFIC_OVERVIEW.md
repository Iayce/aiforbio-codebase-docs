# [项目名称] — 科学概览

> 模板：docgen 时替换占位符；删除本行说明。

**证据索引**：见文末「关键源码引用」。

---

## 这是什么

一段话：科学问题、输入输出、与论文/README 的关系 `[VERIFIED: README.md]`。

## 架构摘要

 prose：主要模块如何协作（design / train / infer / filter 等）。

```mermaid
graph TB
  subgraph Input
    Spec[YAML / 结构输入]
  end
  subgraph Core
    Model[核心模型]
    Pipeline[Pipeline 步骤]
  end
  subgraph Output
    Artifacts[结构 / 序列 / metrics]
  end
  Spec --> Pipeline
  Pipeline --> Model
  Model --> Artifacts
```

## Pipeline 鸟瞰

| 阶段 | 职责 | 典型产物 |
|------|------|----------|
| … | … | … |

链到详细数据流：[DATA_AND_PIPELINE.md](./DATA_AND_PIPELINE.md)

## 目录地图

| 路径 | 职责 |
|------|------|
| `src/...` | … |
| `example/` | … |
| `tests/` | … |

## 领域词汇表

| 术语 | 英文 | 含义 |
|------|------|------|
| binder | binder | … |
| protocol | protocol | … |

## 关键设计决策（ADR-lite）

### 决策 1：[标题]

- **背景**：…
- **选择**：… `[INFERRED]` 或 `[VERIFIED: path:line]`
- **后果**：…

（≥3 条；不足则写「未发现需单独记录的决策」）

## 相关文档

- [模型与数学](./MODEL_AND_MATH.md)
- [数据与 Pipeline](./DATA_AND_PIPELINE.md)
- [运行手册](./RUNBOOK.md)

## 关键源码引用

- `path/to/entry.py` — CLI / 主入口
- `path/to/pipeline.py` — pipeline 编排
- …
