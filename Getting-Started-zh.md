# 快速开始

[English](Getting-Started) · [首页](Home) · [MCP 与终端接入](MCP-and-Clients-zh) · [常见问题](FAQ-zh) · [共建与验证](Contributing-zh)

按你的使用方式选择一条最短上手路径（基于 **`v1.0.7+`**）：

- **路径 A（Python 库嵌入）：** 零第三方依赖，在自己的 Python Agent 里直接使用持久化记忆。
- **路径 B（独立 HTTP MCP 服务）：** 一行命令让 Claude Code、Cursor、Codex、Kiro、DSH 等客户端共享同一份本地记忆空间。

---

## 路径 A：Python 零依赖起步

需要 **Python 3.12+** 和支持 FTS5 的 SQLite。手动保存与词法召回不需要 LLM，也不需要任何第三方运行依赖。

```bash
pip install octop-memory
```

在临时目录运行（会创建 `./demo.sqlite`）：

```python
from octop_memory import Memory, MemoryService

memory = Memory(
    namespace="demo",
    backend_config={"db_path": "./demo.sqlite"},
)
memory.store("User prefers Python for backend services", topic="preferences", kind="Preference")

for node in memory.recall("Python"):
    print(node.content)

result = MemoryService(memory).recall("Python")
print(result.rendered)
```

三个核心接口的边界：
- `Memory.store(..., kind=...)` 支持 `"Fact"`、`"Preference"`、`"Decision"`、`"Task"`（默认 `"Fact"`，不调用模型）。
- `Memory.recall()` 返回引用权威 `AtomCard` 的记忆树叶节点。
- `Memory.search()` 搜索归档对话消息与原始记录。
- `MemoryService.recall()` 完成来源筛选、排序、去重与 Token 预算控制，直接产出可注入提示词的上下文。

---

## 路径 B：独立 HTTP MCP 服务，让多个编码终端共享记忆（`v1.0.7+`）

安装 `[server]` 扩展，创建隔离空间、签发按终端独立的 Token 并启动服务：

```bash
pip install "octop-memory[server]"

octop-memory space create my-project --backend sqlite
octop-memory token create --space my-project --name claude-code --scope read,write
octop-memory serve --host 127.0.0.1 --port 8790
```

一行命令为 **Claude Code / Codex / Cursor / Kiro / DSH** 安装自动召回与会话上报 hooks：

```bash
curl -fsSL https://raw.githubusercontent.com/TencentCloud/octop-memory/main/plugins/harness/install.sh \
  | sh -s -- --url http://127.0.0.1:8790/mcp/ --token omcp_…
```

Windows PowerShell 安装、手动 Streamable HTTP MCP JSON 配置（含 Windsurf / Cline）及 OpenClaw / Hermes 接入详见 [MCP 与终端接入](MCP-and-Clients-zh)。

---

## 集成方式速览

| 宿主 | 接入入口 | 宿主需要负责 |
|---|---|---|
| Python 应用 | `Memory` + `MemoryService` | 身份映射、LLM 实现、提炼调度与资源生命周期 |
| 其他语言 / 独立进程 | stdio `octopmemory-bridge` | 按行 JSON-RPC、子进程管理与配置 |
| 编码终端 / MCP 客户端 | `octop-memory serve` + `plugins/harness` | 空间与 Token 管理、终端 hooks 或 MCP JSON 配置 |
| OpenClaw | `@octop-memory/openclaw` | 插件注册、memory slot、hooks 与模型配置 |
| Hermes | `plugins/hermes/octopmemory` | provider 选择并安装至 Hermes 运行时 Python 环境 |
| Octop | `octop-harness` + Octop 管理 API | 产品配置、权限、人审台 UI 与 Agent 生命周期 |

> **关于自动提炼：** 仅安装依赖不会自动启动模型提炼，需配置可用 LLM 并由宿主触发。`MemoryService.extract()` 是同步方法，应在用户回复链路之外调度，并检查返回的 `failure_reason`。OpenClaw 配好 `llm.endpoint` 与提炼开关后可在采集后触发提炼；Hermes 当前 `sync_turn()` 仅采集原始事件。

---

## 可选依赖

| 安装命令 | 用途 |
|---|---|
| `octop-memory` | SQLite + FTS5 核心与 stdio JSON-RPC bridge（0 运行依赖） |
| `octop-memory[cli]` | CLI 命令行与 OpenClaw 配置命令 |
| `octop-memory[server]` | 独立 HTTP MCP 记忆服务（`octop-memory serve`、空间、Token、管理 API） |
| `octop-memory[postgres]` | PostgreSQL 记忆存储后端 |
| `octop-memory[langgraph]` | SQLite LangGraph checkpointer |
| `octop-memory[langgraph-postgres]` | PostgreSQL LangGraph checkpointer |

可选向量检索（`Chroma` / `Qdrant`）目前为实验性可选接口且默认关闭，详情见 [常见问题与排错](FAQ-zh) 与 [开发状态与待解决问题](Development-Status-zh)。

完整集成契约以主仓库文档为准：[中文集成指南](https://github.com/TencentCloud/octop-memory/blob/main/docs/integrations_CN.md) · [English](https://github.com/TencentCloud/octop-memory/blob/main/docs/integrations.md)。
