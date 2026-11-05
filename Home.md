# Octop Memory Wiki

Persistent, portable memory for agents. / 为 Agent 提供持久、可迁移的记忆。

| English | 中文 |
|---|---|
| [Getting started](Getting-Started) | [快速开始](Getting-Started-zh) |
| [Architecture and repository ownership](Architecture) | [架构与三仓分工](Architecture-zh) |
| [Contributing and validation](Contributing) | [共建与验证](Contributing-zh) |

`octop-memory` is a reusable runtime memory library: it works independently and powers the Octop ecosystem. Hosts provide agent execution and scheduling; this library provides memory capture, extraction, recall, persistence, and migration.

`octop-memory` 是可独立使用、独立发布的运行时记忆基础库，也是 Octop 生态的记忆底座。它不只是生成项目的脚手架：宿主负责 Agent 执行与调度，本库负责记忆采集、提炼、召回、存储与迁移。

## Sources and status / 依据与状态

- Runtime baseline / 运行时依据：[v1.0.3](https://github.com/TencentCloud/octop-memory/releases/tag/v1.0.3), source [dccc47c](https://github.com/TencentCloud/octop-memory/commit/dccc47c91ae26c39c7aec24052443e6ebc73c1f6).
- Released documentation / 已发布文档：[English README](https://github.com/TencentCloud/octop-memory/blob/main/README.md) · [中文 README](https://github.com/TencentCloud/octop-memory/blob/main/README_CN.md).
- Documentation reorganization / 文档整理：[Draft PR #40](https://github.com/TencentCloud/octop-memory/pull/40). The English engineering docs and bilingual integration guide there are previews until merged. / 其中的英文工程文档与双语集成指南在合入前均为预览。

This Wiki explains the project in both languages. Repository code and versioned documents define the contracts. Maintainers should update affected language pairs after relevant merges or releases; this Wiki has no automatic synchronization job.

Wiki 提供双语导读与共建说明，接口契约以对应版本的代码和仓库文档为准。相关代码合入或版本发布后，由维护者同步受影响的中英文页面；目前没有自动同步任务。
