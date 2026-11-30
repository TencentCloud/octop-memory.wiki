# Octop Memory Wiki

**Local-first, auditable, portable long-term memory for LLM agents.**
**本地优先、可审计、可迁移的 LLM Agent 长期记忆引擎。**

Share one traceable memory space across **Claude Code, Cursor, Codex, Kiro, DSH, OpenClaw, Hermes**, and your own Python apps — starting from zero-dependency SQLite and scaling to PostgreSQL.
让 **Claude Code、Cursor、Codex、Kiro、DSH、OpenClaw、Hermes** 与自有 Python 应用共享同一份可溯源的长期记忆，从零依赖 SQLite 起步并按需平滑扩展至 PostgreSQL。

## Documentation Map / 文档导航

| English | 中文 | What you will find / 内容说明 |
|---|---|---|
| [Getting started](Getting-Started) | [快速开始](Getting-Started-zh) | 5-line Python SDK & 1-command HTTP MCP setup / Python 5 行上手与独立 MCP 一键接入 |
| [MCP & client integrations](MCP-and-Clients) | [MCP 与终端接入](MCP-and-Clients-zh) | Standalone `octop-memory serve`, spaces/tokens, coding terminals, OpenClaw & Hermes |
| [FAQ & troubleshooting](FAQ) | [常见问题与排错](FAQ-zh) | Recall empty, extraction setup, HTTP 400/403, FTS5, migration & vector status |
| [Bad cases & evals](Bad-Cases-and-Evals) | [Bad Case 与评测共建](Bad-Cases-and-Evals-zh) | Octop Memory Officers guide: sanitize bad cases & turn them into `evals/` regressions |
| [Architecture & ownership](Architecture) | [架构与三仓分工](Architecture-zh) | Data flow (`RawEvent → Candidate → AtomCard → EntityPage`) & Octop ecosystem boundaries |
| [Contributing & validation](Contributing) | [共建与验证](Contributing-zh) | 5-minute external quick path, local `make all`, plus maintainer validation matrix |
| [Development status & open problems](Development-Status) | [开发状态与待解决问题](Development-Status-zh) | Released vs. `develop` changes, recall work, and known limits |

## Community & Collaboration / 社区与共建

- **Discussions / 社区讨论**: [Public Roadmap (#79)](https://github.com/TencentCloud/octop-memory/discussions/79) · [Octop Memory Officers (#80)](https://github.com/TencentCloud/octop-memory/discussions/80) · [Show & Tell (#81)](https://github.com/TencentCloud/octop-memory/discussions/81)
- **Start contributing / 参与贡献**: [`good first issue`](https://github.com/TencentCloud/octop-memory/labels/good%20first%20issue) · [`help wanted`](https://github.com/TencentCloud/octop-memory/labels/help%20wanted) · [Bad Case Report](https://github.com/TencentCloud/octop-memory/issues/new?template=bad_case_report.yml)
- **Recognition / 贡献者致谢**: [ACKNOWLEDGMENTS.md](https://github.com/TencentCloud/octop-memory/blob/main/ACKNOWLEDGMENTS.md) · [CHANGELOG.md](https://github.com/TencentCloud/octop-memory/blob/main/CHANGELOG.md)
- **Real-time chat / 实时交流**: [Discord](https://discord.gg/QnWdhJxq9h)

## Release Baseline / 版本依据

- **Latest release / 最新正式版**: [v1.0.7](https://github.com/TencentCloud/octop-memory/releases/tag/v1.0.7) (includes standalone HTTP MCP service `octop-memory serve`, terminal client hooks `plugins/harness`, `extraction.keep_rules`/`skip_rules`, and `recall.min_token_coverage`)
- **Repository READMEs / 仓库首页文档**: [English README](https://github.com/TencentCloud/octop-memory/blob/main/README.md) · [中文 README](https://github.com/TencentCloud/octop-memory/blob/main/README_CN.md)
- **Integration contracts / 集成契约**: [English integration guide](https://github.com/TencentCloud/octop-memory/blob/main/docs/integrations.md) · [中文集成指南](https://github.com/TencentCloud/octop-memory/blob/main/docs/integrations_CN.md)

> Versioned code and documents in `TencentCloud/octop-memory` are the canonical source of truth. First-time external PR contributors do **not** need to update this Wiki manually — maintainers synchronize affected Wiki pages during review.
> 仓库内对应版本的代码与文档是接口事实来源。首次参与外部贡献的开发者**无需**手动维护本 Wiki，维护者会在评审合入时协助同步。
