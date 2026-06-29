# AI4S 仓库发现清单（Phase 1）

扫描目标仓库时使用。按优先级并行 Glob/Grep/Read；**不必读每个文件**。

## 1. 项目元数据

| 检查项 | 路径模式 |
|--------|----------|
| 包定义 | `pyproject.toml`, `setup.py`, `setup.cfg` |
| 依赖 | `requirements*.txt`, `environment.yml`, `conda*.yaml` |
| 入口 | `[project.scripts]`, `console_scripts`, `__main__.py` |
| 版本 / Python | `pyproject.toml`, `.python-version` |
| CI | `.github/workflows/*`, `.gitlab-ci.yml` |
| 容器 | `Dockerfile`, `docker-compose*.yml` |

## 2. 文档与科学语境

| 检查项 | 路径 |
|--------|------|
| 用户文档 | `README.md`, `docs/**`, `PYPI_DESCRIPTION.md` |
| 论文链接 | README 中的 arXiv / DOI / citation |
| 示例 | `example/**`, `examples/**`, `demo/**` |
| Notebook | `*.ipynb`（filter、可视化、教程） |

## 3. 模型与训练

| 信号 | Grep / Glob |
|------|-------------|
| 模型定义 | `**/model*.py`, `**/modules/**`, `**/network*.py` |
| 训练脚本 | `**/train*.py`, `**/fit*.py` |
| Lightning | `LightningModule`, `pl.Trainer`, `Trainer(` |
| 损失 | `**/loss*.py`, `criterion`, `loss_fn` |
| 优化 / 调度 | `optimizer`, `lr_scheduler`, `warmup` |
| 检查点 | `checkpoint`, `load_state_dict`, `*.ckpt` |
| 分布式 | `DDP`, `deepspeed`, `FSDP`, `accelerate` |

## 4. 数据

| 信号 | Grep / Glob |
|------|-------------|
| Dataset | `**/dataset*.py`, `**/data*.py`, `DataLoader` |
| 预处理 | `transform`, `preprocess`, `featurize`, `tokenize` |
| 格式 | `.cif`, `.pdb`, `.fasta`, `.npz`, `.h5`, `.parquet` |
| 配置 | `configs/data*.yaml`, `data:` in yaml |

## 5. Pipeline / 推理

| 信号 | Grep / Glob |
|------|-------------|
| CLI | `argparse`, `typer`, `click`, `boltzgen run` 类子命令 |
| 步骤 | `pipeline`, `steps.yaml`, `protocol`, `stage` |
| 设计 spec | `*.yaml` in `example/` |
| 输出目录 | `intermediate_*`, `output`, `workdir` in README/代码 |
| 过滤 / 排名 | `filter`, `rank`, `metrics`, `aggregate` |

## 6. 配置系统

| 系统 | 检测 |
|------|------|
| Hydra | `hydra`, `@hydra.main`, `configs/` 树 |
| OmegaConf | `OmegaConf`, `DictConfig` |
| 纯 YAML + CLI override | `--config`, `merge` |

## 7. 输出 profile.json 字段（可选）

```json
{
  "language": "python",
  "framework": "pytorch",
  "entry_cli": ["boltzgen"],
  "model_paths": [],
  "train_paths": [],
  "data_paths": [],
  "pipeline_paths": [],
  "config_paths": [],
  "existing_docs": [],
  "focus_areas": ["inference", "training", "data", "math"]
}
```

## 8. 停止条件

已能回答即可进入 Phase 2：

- 主 CLI 如何触发 pipeline？
- 模型权重从哪加载？
- 训练（若有）入口在哪？
- 典型输入输出文件格式是什么？
