# Doc Drift 轻量检测（Brownfield）

摘自 doc-authoring / repo-cartographer，用于 docgen Phase 4 或 doc refresh。

## 何时运行

- `docs/` 已存在
- README 很长但可能过时
- 用户说「更新文档」「sync docs」「doc drift」

## 步骤

1. **列出现有文档**：`docs/**`, `README.md`, `ARCHITECTURE.md` 等
2. **读源码真值**：CLI `--help`、argparse 默认值、constants、README 中的命令
3. **逐项对比**：

| 检查项 | 文档来源 | 代码真值 |
|--------|----------|----------|
| CLI 子命令 | README / RUNBOOK | `pyproject` scripts + `--help` |
| 默认路径 | README | 代码常量 / env default |
| Protocol 名 | README 表格 | `protocol` enum 或 yaml |
| 输出目录结构 | README | pipeline 写路径的代码 |
| 依赖版本 | README | `pyproject.toml` |
| 模型下载位置 | README | `cache`, `HF_HOME` 逻辑 |

4. **分级**

| 级别 | 动作 |
|------|------|
| P0 错误 | 必须改（命令不存在、路径错误） |
| P1 过时 | 更新默认值/新 protocol |
| P2 缺失 | 4 文档中补节，不另开文件 |
| P3 风格 | 可选 |

5. **写入**：在 RUNBOOK 末尾「Doc drift 检查清单」更新；其他文件只改受影响段落

## Drift 报告格式（内部，可选 `.aiforbio-docs/drift.md`）

```markdown
## P0
- README 写 `boltzgen design` → 代码仅有 `boltzgen run` [VERIFIED cli.py:xx]

## P1
- ...
```

## 禁止

- 未发现 drift 仍整库重写 4 文档
- 无用户确认删除现有 `docs/` 其他文件
