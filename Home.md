# Octop Memory Wiki

Persistent, portable memory for agents. / 为 Agent 提供持久、可迁移的记忆。

| English | 中文 |
|---|---|
| [Getting started](Getting-Started) | [快速开始](Getting-Started-zh) |
| [Architecture and repository ownership](Architecture) | [架构与三仓分工](Architecture-zh) |
| [Contributing and validation](Contributing) | [共建与验证](Contributing-zh) |
| [Development status and open problems](Development-Status) | [开发状态与待解决问题](Development-Status-zh) |

`octop-memory` is a reusable runtime memory library: it works independently and powers the Octop ecosystem. Hosts provide agent execution and scheduling; this library provides memory capture, extraction, recall, persistence, and migration.

`octop-memory` 是可独立使用、独立发布的运行时记忆基础库，也是 Octop 生态的记忆底座。它不只是生成项目的脚手架：宿主负责 Agent 执行与调度，本库负责记忆采集、提炼、召回、存储与迁移。

## Sources and status / 依据与状态

- Runtime baseline / 运行时依据：[v1.0.3](https://github.com/TencentCloud/octop-memory/releases/tag/v1.0.3), source [dccc47c](https://github.com/TencentCloud/octop-memory/commit/dccc47c91ae26c39c7aec24052443e6ebc73c1f6).
- Released documentation / 已发布文档：[English README](https://github.com/TencentCloud/octop-memory/blob/main/README.md) · [中文 README](https://github.com/TencentCloud/octop-memory/blob/main/README_CN.md).
- Documentation reorganization / 文档整理：[PR #40](https://github.com/TencentCloud/octop-memory/pull/40) is merged into develop; the English engineering docs and bilingual integration guides are available there. / 已合入 develop，英文工程文档与双语集成指南已可在该分支阅读。
- Atom-only automatic recall / 自动召回只取 Atom：[PR #41](https://github.com/TencentCloud/octop-memory/pull/41) is open against develop and not released. / 目标 develop，尚未合入或发布。Progress and remaining work / 进度与待办：[English](Development-Status) · [中文](Development-Status-zh)。
- Terminal client installer / 编码终端安装器：[PR #47](https://github.com/TencentCloud/octop-memory/pull/47) is merged into develop and is not on `main`. It registers Claude Code, Codex, Cursor, Kiro, and DSH against an Octop memory MCP. / 已合入 develop，尚未进入 `main`。为上述终端注册对 Octop memory MCP 的召回与上报。Install / 安装：[English guide](https://github.com/TencentCloud/octop-memory/blob/develop/docs/integrations.md#terminal-clients) · [中文指南](https://github.com/TencentCloud/octop-memory/blob/develop/docs/integrations_CN.md#终端客户端)。

Repository code and versioned documents define the contracts. Whenever `docs/` changes issues, status, risks, or development plans, update affected English/Chinese Wiki pages in the same work session, with source links and accurate proposed/merged/released labels. PR titles use English by default. There is no automatic synchronization job.

接口契约以对应版本的代码和仓库文档为准。每次 `docs/` 更新问题、进度、风险或开发计划，都在同一轮工作中同步受影响的中英文 Wiki 页面，附上来源并准确区分拟议、已合并和已发布状态。PR 默认使用英文标题。目前没有自动同步任务。
