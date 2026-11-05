# 开发状态与待解决问题

[English](Development-Status) · [首页](Home) · [架构与三仓分工](Architecture-zh) · [共建与验证](Contributing-zh)

已发布运行时基线为 **v1.0.3**。下列问题与计划对照仓库的版本化问题、交接与风险记录维护。PR 检查通过不代表已合并或发布。

## 召回改进

| 问题或计划 | 状态 | 范围与验收 | 下一步 |
|---|---|---|---|
| 原始对话回退让普通聊天进入自动上下文 | [PR #41](https://github.com/TencentCloud/octop-memory/pull/41)，目标 develop，尚未合并 | 拟将自动注入限制为 Atom 事实，可选向量检索也只返回 Atom；没有匹配时返回空。主动搜索仍可读取 raw、页面与宿主文件。不增加模型调用，不删除历史记录。 | 审核并合并；版本发布和消费方升级另行推进。 |
| 已有 Atom 仍可能与当前任务无关 | 待办；PR #41 未实现 | 排序前增加相关性准入；仅同实体或同时间不算合格，同时保留有助于当前回答的稳定偏好和项目约束，允许零召回。 | 评估规则方案及可选的模型批量筛选，核对延迟与成本。 |
| 真实性置信度与长期价值耦合 | 待办；PR #41 未实现 | 先判断长期价值，再评估置信度和重要性。保留可复用的偏好、约束、决策、待办和经验；普通聊天细节可留在 raw。检查鼓励提高 importance 来保留候选的提示。 | 优先评估复用现有抽取调用，再决定是否增加模型工作。 |
| 评测缺少有代表性的负例 | 待办；PR #41 未实现 | 加入客套确认、同实体或同时间但主题无关的查询；衡量误注入，同时验证有用事实仍能召回。 | 扩充合成正负例评测。 |

只取 Atom 不会自动判断已有 Atom 的相关性或价值，以上后续计划仍待完成。

## 验证与宿主边界

PR #41 已记录本地格式、lint、严格 mypy 和完整测试通过，包含真实 PostgreSQL 16；另有 SQLite/PostgreSQL 来源隔离、真实 Harness 源码联调，以及 OpenClaw 插件测试、类型检查和构建。具体结果与跳过的环境见其[测试计划](https://github.com/TencentCloud/octop-memory/pull/41)和 [HANDOFF](https://github.com/TencentCloud/octop-memory/blob/fix/atom-only-auto-recall/docs/agent/HANDOFF.md#atom-only-automatic-recall)。

真实 Hermes 安装 E2E 与运行中的 OpenClaw hooks 仍需单独验收。Hermes 当前只采集 raw，不自动抽取晋升；采用拟议策略后，在存在 Atom 前其自动预取为空。真实 Chroma/Qdrant 集成也仍缺验证。

## 文档状态与维护

[PR #40](https://github.com/TencentCloud/octop-memory/pull/40) 已合入 **develop**，英文工程文档与双语集成指南已可在该分支阅读；这不改变 v1.0.3 的运行时基线。

每次 `docs/` 更新问题描述、进度、已知风险或开发计划，都应在同一轮工作中同步对应 GitHub Wiki 页面。中英文保持一致，引用来源 Issue／PR／revision，区分拟议、已合并和已发布状态。PR 默认使用英文标题。

依据：[develop 项目地图](https://github.com/TencentCloud/octop-memory/blob/develop/docs/agent/PROJECT_MAP.md)、[风险记录](https://github.com/TencentCloud/octop-memory/blob/fix/atom-only-auto-recall/docs/agent/KNOWN_RISKS.md)、[HANDOFF](https://github.com/TencentCloud/octop-memory/blob/fix/atom-only-auto-recall/docs/agent/HANDOFF.md)与 [PR #41](https://github.com/TencentCloud/octop-memory/pull/41)。仓库文档是事实来源，Wiki 本身不会调度或实现这些计划。
