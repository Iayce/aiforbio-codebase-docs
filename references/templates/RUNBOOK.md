# [项目名称] — 运行手册

> 模板：how-to 型；命令必须来自 README 或 `--help`，禁止臆造。

---

## 环境要求

| 项 | 要求 |
|----|------|
| Python | … |
| GPU | … |
| 依赖安装 | `pip install ...` 或 `pip install -e .` |

## 模型与缓存

- 权重下载位置：`~/.cache` 或 `$HF_HOME` … `[VERIFIED: README / 源码]`
- 首次运行体积：…

## 最小可跑通示例

```bash
# 来自 README 的真实命令
your-cli run example/xxx.yaml --output workdir/test ...
```

**预期**：命令成功后 `workdir/test/` 下应出现：

- `config/`, `steps.yaml`
- `intermediate_designs/` …

## 常用命令

| 目的 | 命令 | 说明 |
|------|------|------|
| 检查 spec | `... check ...` | … |
| 完整 pipeline | `... run ...` | … |
| 仅重跑 filter | `... run --steps filtering ...` | … |
| 断点续跑 | `... --reuse` | … |

## 调试与排错

| 现象 | 可能原因 | 处理 |
|------|----------|------|
| OOM | … | … |
| 中断后重跑 | … | `--reuse` |
| filter 参数 | … | notebook / 单独 filtering step |

## Doc drift 检查清单

- [ ] CLI 子命令与 `pyproject` / `--help` 一致
- [ ] README 中的 protocol 名与代码枚举一致
- [ ] 输出目录名与 pipeline 代码一致
- [ ] 默认 cache 路径与实现一致
- [ ] `--num_designs` / `--budget` 含义与文档一致

（brownfield 时填写 P0/P1 发现，见 [drift-detection-lite.md](../drift-detection-lite.md)）

## 延伸阅读

- [科学概览](./SCIENTIFIC_OVERVIEW.md) — 架构与词汇
- [模型与数学](./MODEL_AND_MATH.md) — 损失与公式
- [数据与 Pipeline](./DATA_AND_PIPELINE.md) — 数据流实例
