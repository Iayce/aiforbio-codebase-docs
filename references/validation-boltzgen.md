# boltzgen docgen 验收记录

**日期**：2026-06-29  
**仓库**：`../boltzgen`（clone from HannesStark/boltzgen）  
**模式**：docgen（4 文件）

## 产出

| 文件 | 状态 |
|------|------|
| `boltzgen/docs/SCIENTIFIC_OVERVIEW.md` | 已生成 |
| `boltzgen/docs/MODEL_AND_MATH.md` | 已生成（≥2 损失锚点） |
| `boltzgen/docs/DATA_AND_PIPELINE.md` | 已生成（yaml→output walkthrough） |
| `boltzgen/docs/RUNBOOK.md` | 已生成 |

## 验收清单

- [x] 仅 4 个主文档，无 Diátaxis 19 文件树
- [x] `boltzgen run` 命令与 README 一致
- [x] protocol 表与 `cli/boltzgen.py:80-112` 一致
- [x] 中间目录名与 README Pipeline output 一致
- [x] MODEL 含 distogram + diffusion 代码锚点
- [x] 中文为主，术语保留英文

## 模板微调说明

验收后未改模板结构；boltzgen 验证确认 templates 中 protocol 表、pipeline 阶段表、置信度标签字段适用 AI4S CLI 仓库。
