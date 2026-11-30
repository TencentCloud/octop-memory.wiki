# 共建与验证

[English](Contributing) · [首页](Home) · [快速开始](Getting-Started-zh) · [Bad Case 与评测共建](Bad-Cases-and-Evals-zh)

欢迎加入 **Octop Memory** 共建！无论是修复 Bug、提交脱敏的记忆 Bad Case、补充宿主接入文档/示例，还是提交功能 PR，我们都非常欢迎。

---

## 外部贡献者 5 分钟快速路径

首次参与贡献，**不需要**提前通读所有内部工程文档：

1. **认领任务**：从 [`good first issue`](https://github.com/TencentCloud/octop-memory/labels/good%20first%20issue) 或 [`help wanted`](https://github.com/TencentCloud/octop-memory/labels/help%20wanted) 中挑选一个任务（在 Issue 下留言认领，维护者会 Assign 给你避免撞车）；较大的架构想法建议先在 [GitHub Discussions](https://github.com/TencentCloud/octop-memory/discussions) 讨论对齐。
2. **准备本地环境**（Python 3.12+、带 FTS5 的 SQLite 和 `uv`；也可以直接通过 `.devcontainer/devcontainer.json` 在 GitHub Codespaces 或 VS Code Dev Containers 一键打开）：
   ```bash
   git clone https://github.com/<your-fork>/octop-memory.git
   cd octop-memory
   git switch -c fix/short-topic origin/develop   # 或 feature/...
   make install
   make install-hooks
   ```
3. **编写实现与合成测试**：使用合成数据和临时数据库（`tmp_path`）复现问题或覆盖新行为。
4. **运行本地门禁**：执行 `make all`（自动完成 ruff 格式化/检查、严格 mypy 类型检查和 pytest）。
5. **向 `develop` 分支发起 PR**：使用简洁的英文 PR 标题，写清改动内容和验证方式即可（`main` 仅用于发版和热修）。

> **首次 PR 免维护内部文档：** 外部贡献者提交聚焦的缺陷修复、单测、示例或文档更新时，**无需**自己修改内部 `docs/agent/*`（`HANDOFF.md` / `PROJECT_MAP.md` / `README_AUDIT.md`）或同步双语 Wiki，维护者会在评审合入时协助补齐。
>
> **贡献者致谢：** 合入的 PR 与被采纳的 Issue / Bad Case 均会在 [`CHANGELOG.md`](https://github.com/TencentCloud/octop-memory/blob/main/CHANGELOG.md)、GitHub Release Notes 以及 [`ACKNOWLEDGMENTS.md`](https://github.com/TencentCloud/octop-memory/blob/main/ACKNOWLEDGMENTS.md) 中署名致谢。

### 中英双语社区约定

- Issue、Discussion 与 Bad Case 反馈**中英文皆可**；
- PR 标题默认使用英文（如 `fix(cli): ...`、`docs(integrations): ...`、`feat(recall): ...`），便于自动生成统一的 Release Notes；
- 请遵守 [行为准则 (CODE_OF_CONDUCT.md)](https://github.com/TencentCloud/octop-memory/blob/main/CODE_OF_CONDUCT.md)，切勿提交 `.env`、真实个人数据库、日志或密钥。

---

## 维护者与编码 Agent 深度规范

权威规则以仓库内的 [`CONTRIBUTING.md`](https://github.com/TencentCloud/octop-memory/blob/main/CONTRIBUTING.md) 与 [`AGENTS.md`](https://github.com/TencentCloud/octop-memory/blob/main/AGENTS.md) 为准，Wiki 说明不覆盖仓库契约。

### 按改动影响选择验证级别

| 改动类型 | 最低有效验证证据 |
|---|---|
| 文档与导航 | `uv run pytest tests/test_agent_docs.py tests/test_architecture_boundaries.py -q`，检查本地链接、锚点与中英文契约一致 |
| 提炼 / 召回 / 晋升 | 聚焦行为测试 + `make all`；验证来源、排序、原话依据、预算与写入结果 |
| 公共读写、Schema、SQL 与事务 | SQLite 与真实 PostgreSQL（`TEST_POSTGRES_DSN`）同组断言通过，确认 PG 用例实际执行未跳过 |
| RPC、MCP 服务、插件 hooks/配置 | 契约测试 + 插件校验（OpenClaw 单独执行 `npm ci && npm test && npm run build`）；隔离环境真宿主验收 |
| 跨仓公共接口 | 关联 PR，并按 **memory → Harness → Octop** 依赖顺序发布 |

### 内部工程文档分工（`docs/agent/`）

| 文档 | 职责 |
|---|---|
| `PROJECT_MAP.md` | 模块入口、调用链、数据与配置流 |
| `DECISIONS.md` | 稳定 ADR 编号、设计取舍与替代关系 |
| `TEST_MATRIX.md` | 按改动范围的验证命令与可选环境 |
| `KNOWN_RISKS.md` | 未解决限制、触发条件与缓解措施 |
| `GLOSSARY.md` | 共享术语与易混名称 |
| `README_AUDIT.md` | 对外声明与实际实现的逐条核对 |
| `HANDOFF.md` | 进行中的代码任务、验收标准与下一步 |
