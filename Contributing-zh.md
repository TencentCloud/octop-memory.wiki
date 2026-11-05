# 共建与验证

[English](Contributing) · [首页](Home) · [快速开始](Getting-Started-zh) · [架构与三仓分工](Architecture-zh)

## 开始一次范围明确的修改

修改前阅读仓库的 [AGENTS.md](https://github.com/TencentCloud/octop-memory/blob/main/AGENTS.md) 与 [CONTRIBUTING.md](https://github.com/TencentCloud/octop-memory/blob/main/CONTRIBUTING.md)，贡献规则以仓库文件为准。[PR #40](https://github.com/TencentCloud/octop-memory/pull/40) 已将英文整理版合入 develop；开发规则应核对目标分支，Wiki 说明不会覆盖仓库规则。

需要 Python 3.12+、支持 FTS5 的 SQLite 和 uv：

```bash
git clone https://github.com/TencentCloud/octop-memory.git
cd octop-memory
git switch develop
git switch -c feature/your-change
make install
make install-hooks
make all
```

修复使用 `fix/*`。PR 默认使用英文标题，除非明确要求其他语言。功能／修复 PR 以 `develop` 为目标；`main` 用于生产发布。`make all` 包含格式化、lint、严格 mypy 和 pytest，格式化可能改写文件；pre-commit hook 会运行这套检查。

实现前，在 Issue/PR 中写清实际／预期行为或用户场景、范围、兼容性、最小复现和验收标准。根据[职责指南](Architecture-zh)判断主仓，检查真实调用方，保留工作区已有的无关改动。

## 根据影响选择验证

| 修改 | 最低有效证据 |
|---|---|
| 文档／导航 | 链接和锚点、公开表述与代码一致、双语命令／契约对齐；适用时运行仓库文档检查 |
| 提炼／召回／晋升 | 相关行为测试与仓库完整 gate；说明来源、排序、证据、预算及最终写入的变化 |
| 公开读写、schema、SQL、事务、后端契约 | SQLite 与真实 PostgreSQL 的相同行为断言，使用 `TEST_POSTGRES_DSN`，确认相关 PG 用例实际执行 |
| RPC、插件 hooks／配置 | 契约测试与插件检查；隔离环境中的真实宿主安装、I/O、生命周期与提示词注入验收 |
| Harness 生命周期／模型／配置转发 | 实际加载新 memory revision 的 Harness 测试，必要时联动消费宿主验收 |
| Octop UI／API／设置 | 权限与 API/UI 测试，并验证保存的配置确实到达运行中的 Harness/memory 链路 |
| Checkpoint／迁移／清理 | 读取兼容、备份恢复、暂停恢复协调，并审查 Octop 已有的直接读表消费者 |

memory 测试全绿不等于跨仓验收。记录实际加载的包版本／源码 revision、命令、失败、跳过和环境限制。向量 mock 测试、跳过的 PostgreSQL／真实宿主用例，不能证明真实集成通过。使用合成数据和临时数据库。

新公开接口跨仓时，关联各仓 PR，按需遵循 **memory → Harness → Octop** 的依赖顺序发布；更新消费方依赖声明／lockfile，并核对实际安装版本。本地源码联调成功，并不等于已发布用户获得修复。

## 维护工程知识

更新已有版本化文档，不为每个任务新建文件：

| 文档 | 记录内容 |
|---|---|
| `docs/agent/PROJECT_MAP.md` | 模块、调用链、数据／配置流 |
| `docs/agent/DECISIONS.md` | 长期有效的取舍、稳定 ADR 编号与替代关系 |
| `docs/agent/TEST_MATRIX.md` | 验证命令与所需环境 |
| `docs/agent/KNOWN_RISKS.md` | 未解决的代码缺口、限制和缓解方式 |
| `docs/agent/GLOSSARY.md` | 共用术语 |
| `docs/agent/README_AUDIT.md` | 公开表述与实现核对 |
| `docs/agent/HANDOFF.md` | 活跃工作、验证、未决项、下一步 |

普通措辞、链接、样式或构建维护不需要新 ADR 或工程活动日志；如果同时改变运行时行为／数据契约，就更新拥有这些事实的文档。已完成任务的细节保留在 PR/Issue/Git 历史中。

## 文档语言与 Wiki 更新

仓库保持 **AGENTS.md、CONTRIBUTING.md 与 docs/agent/ 使用英文**，**README 与集成指南保留中英文**。双语技术标识、示例、默认值和能力限制保持一致。PR #40 已合入 develop。

每次 `docs/` 更新问题描述、进度、已知风险或开发计划，都应在同一轮工作中同步对应 GitHub Wiki 页面：

1. 阅读修改后的版本化文档和实际 Issue／PR 状态，确定受影响的 Wiki 页面，包括[开发状态](Development-Status-zh)。
2. 同步更新中英文，包括示例和能力限制。
3. 区分拟议、已合并和已发布行为。待合入内容引用来源 PR／revision；版本发布后才更新已发布基线。
4. 核对导航、来源和状态；Wiki commit 中写明来源 PR／revision，如访问权限阻止同步，则报告具体待同步页面。

目前没有自动同步任务。Wiki 编辑直接发布，有独立 Git 历史，与代码 PR 分开。凭据、真实记忆、数据库／WAL、导出包和个人运维细节不得放入公开文档；漏洞通过 [SECURITY.md](https://github.com/TencentCloud/octop-memory/blob/main/SECURITY.md) 指定渠道报告。

依据：[develop AGENTS](https://github.com/TencentCloud/octop-memory/blob/develop/AGENTS.md)、[贡献指南](https://github.com/TencentCloud/octop-memory/blob/develop/CONTRIBUTING.md)、[测试矩阵](https://github.com/TencentCloud/octop-memory/blob/develop/docs/agent/TEST_MATRIX.md)与 [PR #41 约定更新](https://github.com/TencentCloud/octop-memory/pull/41)。运行时基线为 v1.0.3；待合入改动见[开发状态](Development-Status-zh)。
