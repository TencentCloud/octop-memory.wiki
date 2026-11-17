# 架构与三仓分工

[English](Architecture) · [首页](Home) · [快速开始](Getting-Started-zh) · [共建与验证](Contributing-zh)

## 项目定位

`octop-memory` 是可独立使用、独立发布的运行时记忆基础库，提供 Python 库、CLI 与 JSON-RPC bridge。它的定位超过“生成项目的脚手架”：没有 Octop 部署，也没有相邻仓库检出时，仍应能够工作。

```text
Octop product ──→ octop-harness agent runtime ──→ octop-memory
      └────────→ memory-management APIs ────────→ octop-memory

Other Python / JSON-RPC hosts ─────────────────→ octop-memory
```

记忆库的生产代码不能反向导入上层两个仓库。Octop UI 中出现的问题可能来自任意一层，应沿真实调用链判断归属。

## 应该改哪个仓库？

| 行为 | 主要归属 | 关联工作 |
|---|---|---|
| 采集规则、提炼分批与结果、晋升、证据、冲突、召回来源／排序／预算 | **octop-memory** | 检查 Harness 与 Octop 的公开接口／结果消费者；算法保持共用。 |
| 何时采集／提炼、提示词注入与回放、记忆工具绑定、后台审核／维护、资源复用与关闭 | **octop-harness** | 调用记忆库 API；涉及产品开关或持久化设置时联动 Octop。 |
| Octop Agent 的辅助模型选择／回退、provider 适配、重试／超时、配置转发 | **octop-harness** | Octop 负责配置 UI／存储／映射；记忆库负责通用 LLM 协议与算法预算。 |
| USER.md/MEMORY.md 会话加载、运行时指令、Agent 文件写保护 | **octop-harness** | Octop 负责用户编辑、保存和 owner 权限；记忆库负责语义协调与召回去重。 |
| 记忆设置、HTTP/CLI、审核 UI、权限、备份恢复协调、主动提醒产品流程 | **Octop** | 通过 Harness 配置和公开记忆 API 生效；存储维护时协调暂停／恢复。 |
| schema、SQL、namespace、checkpoint 编码、迁移、通用空间维护 | **octop-memory** | 审查 Harness 生命周期，以及 Octop 现有的直接读库、备份恢复工具。 |
| OpenClaw/Hermes hooks、工具 schema、安装与配置转换 | **octop-memory 的 `plugins/<host>/`** | 复用记忆库 Runtime；这些适配器不依赖 Harness 或 Octop。 |
| Claude Code、Codex、Cursor、Kiro、DSH 的召回与上报 hook | **octop-memory 的 `plugins/harness`** | 用用户 token 调用 Octop memory MCP，在客户端解析 transcript。DSH 使用原生插件 `dsh-octop-memory`。[PR #47](https://github.com/TencentCloud/octop-memory/pull/47) 已合入 develop，尚未从 `main` 发布。 |

例如，事实排序错误改 memory；空闲后没有触发提炼改 Harness；提炼开关保存错误改 Octop。USER.md 冲突可能跨三仓：Octop 负责产品编辑，Harness 负责加载新文件与后台调度，memory 负责语义退役和审核候选。

## 去哪里找代码？

下列路径相对各仓库的 `src/`，另有注明的除外。

| 仓库 | 入口 |
|---|---|
| [octop-memory](https://github.com/TencentCloud/octop-memory) | `octop_memory/core.py`、`service.py`、`application/runtime.py`、`pipeline/`、`storage/backends/`、`operations/`；仓库根目录 `plugins/` |
| [octop-harness](https://github.com/TencentCloud/octop-harness) | `octop_harness/memory/runtime.py`、`store.py`、`llm_client.py`；`middleware/memory.py`、`memory_recall.py`、`filesystem_guard.py`；`builtin/tools/memory_tools.py`；`config/__init__.py`、`agent.py` |
| [Octop](https://github.com/TencentCloud/Octop) | `octop/infra/agents/manager.py`、`infra/agents/memory/`；`api/common/memory_client.py`；`api/routers/memory*.py`、`agent_files.py`；仓库根目录 `dashboard/src/pages/Agent/Memory/` |

注意两个同名 `MemoryRuntime`：memory 的 `application.runtime.MemoryRuntime` 是与宿主无关的流程编排；Harness 的 `memory.runtime.MemoryRuntime` 负责 Agent 模型、工具、中间件和资源装配。

## 数据与调用链

```text
RawEvent ──extraction──→ Candidate ──promotion──→ AtomCard ──regeneration──→ EntityPage
    └──episode extraction──→ Episode                └──atom_id──→ tree leaf
```

`AtomCard` 是事实的权威实体；树叶引用它，树只是组织视图，不是独立召回源。Episode 从原始事件并行提炼。Journal 记录特定决策，不记录每次变更。手动 `Memory.store()` 不调用 LLM，直接建立证据／候选／事实／树叶链。

`MemoryService` 与 JSON-RPC `Bridge` 共用 application 编排。pipeline/storage/domain 不能依赖 adapters，后端 SQL 留在 storage。`MemoryService.recall()` 还会直接调用 prompt pipeline，因此工具搜索配置与提示词召回配置需要分别核对。

显式保存分类已在 [memory PR #42](https://github.com/TencentCloud/octop-memory/pull/42) 合入 develop，宿主改动见 [Harness PR #235](https://github.com/TencentCloud/octop-harness/pull/235)：为 `store`／`save` 和“记住”工具增加调用方选择的 `kind=Fact/Preference/Decision/Task`，保留 Candidate 类别，不增加模型调用。省略仍为 Fact；类别与主题、实体类型分开。不增加 schema、不重新分类历史内容。memory #42 已合并待发布；Harness #235 等支持该 API 的 memory 版本发布、bump 依赖后再合并。已发布 v1.0.3 尚无此参数。验证与发布顺序见[开发状态](Development-Status-zh#记住的显式保存分类)。

## 召回策略与待合入工作

已发布的 v1.0.3 pipeline 可能回退召回原始对话。[PR #41](https://github.com/TencentCloud/octop-memory/pull/41) 已合入 develop、尚未发布，将自动注入限制为 Atom，不再回退 raw／页面摘要，主动工具继续多源搜索。可选向量命中也仍返回 Atom，不增加模型调用或删除历史记录。

相关性准入、独立长期价值判断和负例评测仍是待办。来源限制不会解决已有 Atom 的低价值或跨主题问题。验收与发布边界见[开发状态](Development-Status-zh)。

## 共建时必须守住的契约

- Runtime 增量提炼把 Candidate 与持久化游标放在同一事务，成功后才更新内存进度；晋升、页面再生与 Episode 阶段有各自结果。底层 extractor 的失败语义不同。
- 自动页面再生必须原子检查快照的 `mutation_version`，校验失败不能回退为无条件写入。旧的底层公开调用未传 expected version 时仍保持兼容。
- `save()` 保存后通知非阻塞调度器；宿主 worker 调用同步的 `review_new_memory()`。当前手动文件用于协调，实际聊天快照用于召回去重，两种输入不能互换。
- 运行时错误过滤依赖结构化来源 `payload.octop_runtime_error=true`，不靠意图关键词。显式保存与人工确认保留来源保护。
- SQLite 与 PostgreSQL 均为受支持的记忆后端。记忆 namespace 与 `checkpoint_ns` 不同；可选向量索引与宿主文件的 SQLite 索引另有职责。

## 当前验证边界

真实 Chroma/Qdrant 集成尚未验证。PostgreSQL GC 有既存能力缺口；SQLite checkpoint 去重／裁剪明确拒绝 PostgreSQL。Hermes 当前构造 SQLite，只采集而不自动提炼；关闭流程不能保证所有慢任务完成，也不关闭记忆后端。宿主文件索引生成快照，不代表语义审核完成。使用这些能力前，应查看对应版本的风险记录。

依据：[v1.0.3 代码](https://github.com/TencentCloud/octop-memory/tree/dccc47c91ae26c39c7aec24052443e6ebc73c1f6/src/octop_memory)、[develop 项目地图](https://github.com/TencentCloud/octop-memory/blob/develop/docs/agent/PROJECT_MAP.md)、[待合入召回风险记录](https://github.com/TencentCloud/octop-memory/blob/develop/docs/agent/KNOWN_RISKS.md)与 [PR #41](https://github.com/TencentCloud/octop-memory/pull/41)。PR #40 已将文档合入 develop；运行时行为应核对实际消费版本。
