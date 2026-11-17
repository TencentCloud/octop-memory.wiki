# 快速开始

[English](Getting-Started) · [首页](Home) · [架构与三仓分工](Architecture-zh) · [共建与验证](Contributing-zh)

## 从独立记忆库开始

需要 Python 3.12+ 和支持 FTS5 的 SQLite。核心运行时没有第三方依赖，手动保存与关键词召回不需要 LLM。

```bash
pip install octop-memory
```

在临时工作目录运行，示例会创建 `demo.sqlite`：

```python
from octop_memory import Memory, MemoryService

memory = Memory(
    namespace="demo",
    backend_config={"db_path": "./demo.sqlite"},
)
memory.store("User prefers Python for backend services", topic="preferences")

for node in memory.recall("Python"):
    print(node.content)

result = MemoryService(memory).recall("Python")
print(result.rendered)
```

这个最小 FTS 示例应查询已保存文本中的词。`Memory.recall()` 返回引用事实的树叶节点；`Memory.search()` 搜索归档聊天消息；`MemoryService.recall()` 通过来源选择、排序、去重和预算生成提示词上下文。三者的契约不同。

## 选择集成方式

| 宿主 | 入口 | 宿主需要提供 |
|---|---|---|
| Python 应用 | `Memory` + `MemoryService` | 身份映射、LLM 实现、调用时机、后台任务、资源生命周期 |
| 其他语言／独立进程 | stdio `octopmemory-bridge` | 按行 JSON-RPC、进程生命周期、配置 |
| OpenClaw | `@octop-memory/openclaw` | 插件注册、memory slot、hooks、模型配置 |
| Hermes | `plugins/hermes/octopmemory` | provider 选择，并安装到 Hermes 实际使用的 Python 环境 |
| 编码终端 | `plugins/harness`（`octop-memory-harness`） | Claude Code、Codex、Cursor、Kiro、DSH 的 hook，调用 Octop memory MCP。[PR #47](https://github.com/TencentCloud/octop-memory/pull/47) 已合入 develop，尚未进入 `main` |
| Octop | `octop-harness` 集成及 Octop 管理 API | 产品配置、权限、HTTP/UI、Agent 生命周期 |

安装模型依赖不会自动开始提炼。必须配置可用 LLM，并由宿主实际触发提炼。Python 的 `MemoryService.extract()` 是同步方法，应在回复链路外调度；除了传输错误，也要检查 `failure_reason` 和各阶段结果。

OpenClaw 在 hook、提炼开关和 `llm.endpoint` 均配置后，可以在采集后触发提炼。当前 Hermes provider 的 `sync_turn()` 只采集原始事件，不调用提炼；Hermes 的 `profile` 也不会展开 OpenClaw 的 TypeScript profile 默认策略。

详细命令、配置字段、排障与更名迁移见 develop 分支的[中文集成指南](https://github.com/TencentCloud/octop-memory/blob/develop/docs/integrations_CN.md)与[英文版](https://github.com/TencentCloud/octop-memory/blob/develop/docs/integrations.md)。PR #40 已将这些指南合入 develop；已安装版本应核对对应版本文档。[开发状态](Development-Status-zh)区分待合入的召回改动与已发布行为。

## 存储与可选能力

| 安装项 | 能力 |
|---|---|
| `octop-memory` | SQLite 核心与 JSON-RPC bridge |
| `octop-memory[cli]` | CLI 与 OpenClaw 配置命令 |
| `octop-memory[postgres]` | PostgreSQL 记忆后端 |
| `octop-memory[langgraph]` | SQLite LangGraph checkpointer |
| `octop-memory[langgraph-postgres]` | PostgreSQL LangGraph checkpointer |

显式选择 namespace 与数据库位置，数据库凭据放在部署配置中。记忆 namespace 与 LangGraph 的 `checkpoint_ns` 是不同的标识。

Chroma/Qdrant 适配器是可选索引，不能代替 SQLite/PostgreSQL；当前测试使用 fake/mock，尚未验证真实向量服务兼容性。Dashboard 当前需要源码检出，相关模块没有包含在 wheel 中。

可迁移的 `.hmpkg` 包含记忆数据，与运行时数据库一样不要提交到源码仓库。旧安装应遵循集成指南的迁移步骤；安装新包不会自动移动旧数据与配置。

## 验证完整链路

使用合成测试对话，核对实际配置的 namespace 与数据库。依次验证采集、提炼及 Candidate/Atom 结果、工具搜索与读取，以及模型提示词中是否实际注入记忆。doctor/probe 成功或搜索命中，不能单独证明 Agent 已经获得记忆。

依据：[已发布中文 README](https://github.com/TencentCloud/octop-memory/blob/main/README_CN.md)、[公开 API 示例](https://github.com/TencentCloud/octop-memory/blob/main/examples/basic_usage.py)、[v1.0.3 Service](https://github.com/TencentCloud/octop-memory/blob/dccc47c91ae26c39c7aec24052443e6ebc73c1f6/src/octop_memory/service.py)及 [develop 集成指南](https://github.com/TencentCloud/octop-memory/blob/develop/docs/integrations_CN.md)。运行时基线为 v1.0.3；PR #40 已合入 develop，PR #41 仍待合入。
