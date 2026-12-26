# 开发状态与待解决问题

[English](Development-Status) · [首页](Home) · [架构与三仓分工](Architecture-zh) · [共建与验证](Contributing-zh)

## 已合入 `develop`

[#140](https://github.com/TencentCloud/octop-memory/pull/140) ([f2208aa](https://github.com/TencentCloud/octop-memory/commit/f2208aa7f8cfe25802ef3b91b72c4a47a8267b13)) 更新了单人记忆复核流程。Codex 提议更改已保存的值时需要人工批准。审核期间如果证据发生变化，请重新打开草稿。系统会保留旧值，直到审核人确认唯一且仍然有效的替换目标。

自动召回仍只使用正式记忆。宿主获得历史查证授权后，可调用 Python 的 `MemoryService.recall`，传入当前会话标识并设置 `include_evidence=True`，最多补充一条标明不可信的原文。默认的 `fallback` 策略只在没有选中正式记忆时补充原文。撤回限制会延续到清理后保留的直接回复。旧库缺少记录时无法还原全部排除关系，详见[接入指南](https://github.com/TencentCloud/octop-memory/blob/develop/docs/integrations_CN.md#候选记忆的证据)。中文冲突误报仍需更多原始样例，继续由 [Issue #109](https://github.com/TencentCloud/octop-memory/issues/109) 跟踪。

[#96](https://github.com/TencentCloud/octop-memory/pull/96) ([7c22a43](https://github.com/TencentCloud/octop-memory/commit/7c22a435b99d34da2bfceed7288984bfc53b9ddb)) 增加双语 PR 模板、[开发容器](https://github.com/TencentCloud/octop-memory/blob/develop/.devcontainer/devcontainer.json) 和[终端接入指南](https://github.com/TencentCloud/octop-memory/blob/develop/plugins/harness/README_CN.md)。首次提交欢迎语与合并致谢根据 PR 标题决定中英文顺序。

以上记录说明开发分支进度，安装包版本请查阅[发布记录](https://github.com/TencentCloud/octop-memory/releases)。

## 早期开发记录

以下记录以 **v1.0.3** 为当时的发布基线，保留各项改动当时的待办。

## 终端客户端安装器

[PR #47](https://github.com/TencentCloud/octop-memory/pull/47) 已合入 `develop`，合并提交为 `87e7d97`。`plugins/harness`（包名 `octop-memory-harness`）为 Claude Code、Codex、Cursor、Kiro、DSH 注册召回与上报 hook。客户端本地解析 transcript，再对 Octop memory MCP 调用 `memory_capture(events=...)`。DSH 加载原生插件 `dsh-octop-memory`。安装脚本在 `develop`；`main` 还没有这些文件，也还没有发布这个包。

命令和各终端目录见[英文集成指南](https://github.com/TencentCloud/octop-memory/blob/develop/docs/integrations.md#terminal-clients)与[中文集成指南](https://github.com/TencentCloud/octop-memory/blob/develop/docs/integrations_CN.md#终端客户端)。

## 召回改进

| 问题或计划 | 状态 | 范围与验收 | 下一步 |
|---|---|---|---|
| 序列化图片占用原始记忆主动搜索的名额 | 待审核，尚未发布，见 [Memory PR #54](https://github.com/TencentCloud/octop-memory/pull/54) | SQLite 和 PostgreSQL 在截断结果前用配文匹配和排序，纯图片不占结果名额。保留已有原始记录和完整的路径读取。宿主升级旧库时运行 `octop-memory db upgrade-index`。漏迁仍可记录对话，搜索会同时返回可用结果和升级提示。已用 SQLite 和 PostgreSQL 16 旧库验证。 | 审核库侧 PR。工具侧保护和兼容性测试见 [Harness PR #291](https://github.com/TencentCloud/octop-harness/pull/291)。跟踪 [Octop issue #2989](https://github.com/TencentCloud/Octop/issues/2989)。 |
| 原始对话回退让普通聊天进入自动上下文 | [PR #41](https://github.com/TencentCloud/octop-memory/pull/41)，已合入 develop，尚未发布 | develop 已将自动注入限制为 Atom 事实，可选向量检索也只返回 Atom；没有匹配时返回空。主动搜索仍可读取 raw、页面与宿主文件。不增加模型调用，不删除历史记录。 | 版本发布和消费方升级另行推进；v1.0.3 尚不含此改动。 |
| 已有 Atom 仍可能与当前任务无关 | 可选的覆盖率阈值已随 [#56](https://github.com/TencentCloud/octop-memory/pull/56) 合入 `develop`。[#65](https://github.com/TencentCloud/octop-memory/pull/65) 待审。 | 阈值默认是零。#65 在实体配额、去重和原始记录回退前过滤候选，识别已解析的项目名和数字，并按结果上限区分缓存。本地 MCP 检查在 SQLite 和 PostgreSQL 16 均通过。 | 审查 #65，并用实际工作负载中的有效和无关结果评估阈值。 |
| 真实性置信度与长期价值耦合 | 待办；PR #41 未实现 | 先判断长期价值，再评估置信度和重要性。保留可复用的偏好、约束、决策、待办和经验；普通聊天细节可留在 raw。检查鼓励提高 importance 来保留候选的提示。 | 优先评估复用现有抽取调用，再决定是否增加模型工作。 |
| 评测缺少有代表性的负例 | 待办；PR #41 未实现 | 加入客套确认、同实体或同时间但主题无关的查询；衡量误注入，同时验证有用事实仍能召回。 | 扩充合成正负例评测。 |

覆盖率衡量词项重合程度。已存事实的长期价值、以及能否召回措辞不同但有用的事实，仍需单独评估。

## “记住”的显式保存分类

已发布 v1.0.3 的手动保存路径将 Candidate 类型固定为 Fact。[memory PR #42](https://github.com/TencentCloud/octop-memory/pull/42) 已于 2026-11-06 合入 develop（70d9cdf），其 API 尚未发布。[Harness PR #235](https://github.com/TencentCloud/octop-harness/pull/235) 仍开放、目标 develop，等待支持该 API 的 memory 版本发布后再 bump 依赖并合并。

`Memory.store(kind=...)` / `MemoryService.save(kind=...)` 接受 Fact、Preference、Decision、Task；当前对话模型在已有工具调用中选择 `memory_save(..., kind=...)`，不增加分类模型调用。省略仍默认 Fact；类别与主题、实体类型分开。保留原始证据、用户来源、事务回滚和既有后台审核调度，拒绝非法类别与直接晋升 ConflictCandidate。历史事实保持原样，保存 Task 不代表创建提醒。

本地完整检查：memory **1640 通过、4 项环境或可选跳过**，Harness **1989 通过、28 项可选或环境跳过**；两仓格式、lint、类型检查通过，并实际加载修改源码。SQLite／真实 PostgreSQL 专项分类验证 **22 通过、无跳过**；真实源码 Harness 定向测试 **83 通过**。新增回归在修复前失败。另用已发布 memory v1.0.3 验证：旧式 Fact 保存正常，分类保存明确提示升级，不静默降级。确定性测试不代表已验证真实对话模型的分类准确率。

线上 Actions：memory 的 Python 3.12／3.13，以及 Harness 的正式依赖质量门禁与独立分类源码契约均通过。新旧记忆库环境分别通过同组 83 项定向测试；独立源码任务固定 memory commit be59cd2，并先断言新 API 存在。memory 首轮 3.12 的既有 PG Atom-only 测试出现空召回，未改代码重跑后通过；根因尚未独立确认，不能归因为分类修复或认定为已解决的超时问题。

已确定接力顺序：等待包含 #42 的下一实际 memory 包发布（不预设版本号）；再 bump Harness 的 memory 最低依赖与锁文件，将临时固定源码的 CI 契约换成发布依赖，验证后合并 #235；发布包含该能力的 Harness；最后在 Octop 接入 PR 中 bump Harness／直接 memory 依赖，验证后合并。记忆库合并不代表 Octop 已接入。当前 Octop develop 声明 harness>=1.0.8、memory>=1.0.3。本次进度同步未额外执行合并或包发布。依据：[ADR-045](https://github.com/TencentCloud/octop-memory/blob/70d9cdf2384b9b7d0b878f77f29a0d4454b64040/docs/agent/DECISIONS.md#adr-045-caller-selected-explicit-save-kinds-accepted-unreleased)、[HANDOFF](https://github.com/TencentCloud/octop-memory/blob/70d9cdf2384b9b7d0b878f77f29a0d4454b64040/docs/agent/HANDOFF.md#explicit-remember-classification) 和[测试矩阵](https://github.com/TencentCloud/octop-memory/blob/70d9cdf2384b9b7d0b878f77f29a0d4454b64040/docs/agent/TEST_MATRIX.md)。

## 恢复 1.0 改名前的 PostgreSQL 记忆

[PR #48](https://github.com/TencentCloud/octop-memory/pull/48) 已合入 `develop`，合并提交为 `50127ac`。它恢复 0.9.6 至 0.9.11 留在 `harness_memory` 的长期记忆和命名空间元数据。当前命名空间为空时，打开即复制。已有新数据时，通过状态和合并 API 处理，合并默认预览。源 schema 保留。[Octop #2960](https://github.com/TencentCloud/Octop/pull/2960) 跟踪相关的 PostgreSQL 孤儿 checkpoint 只报告变更。

[提交 af95446 的 CI](https://github.com/TencentCloud/octop-memory/actions/runs/43357783064) 在 Python 3.12 和 3.13 上均通过，各为 1622 项通过、11 项跳过。两组都运行了手工文档去重测试及全部 27 项旧 schema 测试，开源扫描也通过。本次 CI 未再出现空召回。

此前失败走到了 atom 超时分支。总召回预算为 200 ms，atom 阶段最多 50 ms。稳定后的去重测试固定了计时，仍执行真实 SQLite 检索。生产预算和独立的超时测试保持原样。偶发延迟的根因及其与迁移分支的关系仍待确认。详见[验证记录](https://github.com/TencentCloud/octop-memory/blob/af954462c9725d96ff5ee4cc4bcd479d926219c1/docs/agent/HANDOFF.md#pre-10-postgresql-schema-recovery)。

## PostgreSQL checkpoint 裁剪

[Memory PR #49](https://github.com/TencentCloud/octop-memory/pull/49) 和 [Harness PR #262](https://github.com/TencentCloud/octop-harness/pull/262) 均为指向 `develop` 的草稿。实际裁剪需要调用方核实线程归属，并暂停该线程在所有宿主上的执行、恢复和分叉。定时裁剪跳过共享 PostgreSQL 表。显式裁剪已完成的任务级子图时会保留持久子图，并在需要时重放消息 DeltaChannel。[Octop #2960](https://github.com/TencentCloud/Octop/pull/2960) 处理孤儿只读报告。

临时 PostgreSQL 16 的本地完整检查中，memory 1,631 项通过、12 项跳过，Harness 2,076 项通过、17 项跳过。合成数据分库实验中，另一 agent 和未登记线程的数据保持完整。裁剪后执行 `VACUUM FULL`，三张 checkpoint 表从 6.21 MiB 缩至 1.59 MiB。宿主正式接入需等 memory API 发布。

## 验证与宿主边界

PR #41 已记录本地格式、lint、严格 mypy 和完整测试通过，包含真实 PostgreSQL 16；另有 SQLite/PostgreSQL 来源隔离、真实 Harness 源码联调，以及 OpenClaw 插件测试、类型检查和构建。具体结果与跳过的环境见其[测试计划](https://github.com/TencentCloud/octop-memory/pull/41)和 [HANDOFF](https://github.com/TencentCloud/octop-memory/blob/develop/docs/agent/HANDOFF.md#atom-only-automatic-recall)。

真实 Hermes 安装 E2E 与运行中的 OpenClaw hooks 仍需单独验收。Hermes 当前只采集 raw，不自动抽取晋升；采用 develop 策略后，在存在 Atom 前其自动预取为空。真实 Chroma/Qdrant 集成也仍缺验证。

## 文档状态与维护

[PR #40](https://github.com/TencentCloud/octop-memory/pull/40) 已合入 **develop**，英文工程文档与双语集成指南已可在该分支阅读；这不改变 v1.0.3 的运行时基线。

每次 `docs/` 更新问题描述、进度、已知风险或开发计划，都应在同一轮工作中同步对应 GitHub Wiki 页面。中英文保持一致，引用来源 Issue／PR／revision，区分拟议、已合并和已发布状态。PR 默认使用英文标题。

依据：[develop 项目地图](https://github.com/TencentCloud/octop-memory/blob/develop/docs/agent/PROJECT_MAP.md)、[风险记录](https://github.com/TencentCloud/octop-memory/blob/develop/docs/agent/KNOWN_RISKS.md)、[HANDOFF](https://github.com/TencentCloud/octop-memory/blob/develop/docs/agent/HANDOFF.md)与 [PR #41](https://github.com/TencentCloud/octop-memory/pull/41)。仓库文档是事实来源，Wiki 本身不会调度或实现这些计划。
