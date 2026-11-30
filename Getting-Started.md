# Getting started

[中文](Getting-Started-zh) · [Home](Home) · [MCP & clients](MCP-and-Clients) · [FAQ](FAQ) · [Contributing](Contributing)

Choose the path that matches how you want to use **Octop Memory** (`v1.0.7+`):

- **Path A (Python library):** Embed zero-dependency persistent memory in your own Python agent.
- **Path B (Standalone HTTP MCP server):** Let Claude Code, Cursor, Codex, Kiro, DSH, or any HTTP MCP client share one local memory space.

---

## Path A: Start with the Python library (0 core dependencies)

Requires **Python 3.12+** and SQLite with FTS5. Manual storage and lexical recall need no LLM and no third-party packages.

```bash
pip install octop-memory
```

Run in a temporary directory (creates `./demo.sqlite`):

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

Key contract differences:
- `Memory.store(..., kind=...)` accepts `"Fact"`, `"Preference"`, `"Decision"`, or `"Task"` (default `"Fact"`, no LLM call).
- `Memory.recall()` projects leaf nodes referencing canonical `AtomCard` facts.
- `Memory.search()` searches archived messages / raw records.
- `MemoryService.recall()` runs source selection, ranking, deduplication, and token budgeting for prompt injection.

---

## Path B: Share memory across coding terminals via HTTP MCP (`v1.0.7+`)

Install the standalone HTTP MCP service extra, create an isolated space, issue a per-client token, and start the server:

```bash
pip install "octop-memory[server]"

octop-memory space create my-project --backend sqlite
octop-memory token create --space my-project --name claude-code --scope read,write
octop-memory serve --host 127.0.0.1 --port 8790
```

Connect **Claude Code, Codex, Cursor, Kiro, or DSH** with one command:

```bash
curl -fsSL https://raw.githubusercontent.com/TencentCloud/octop-memory/main/plugins/harness/install.sh \
  | sh -s -- --url http://127.0.0.1:8790/mcp/ --token omcp_…
```

See [MCP & client integrations](MCP-and-Clients) for Windows PowerShell installation, manual Streamable HTTP JSON config (including Windsurf / Cline), OpenClaw, and Hermes.

---

## Choose an integration surface

| Host | Entry point | Host responsibilities |
|---|---|---|
| Python app | `Memory` + `MemoryService` | Identity mapping, LLM client, extraction scheduling, lifecycle |
| Other languages / subprocess | stdio `octopmemory-bridge` | Line-delimited JSON-RPC, process lifecycle, config |
| Coding terminals / MCP clients | `octop-memory serve` + `plugins/harness` | Space/token management, local terminal hooks or MCP JSON config |
| OpenClaw | `@octop-memory/openclaw` | Plugin registration, memory slot, hooks, LLM config |
| Hermes | `plugins/hermes/octopmemory` | Provider selection inside Hermes's Python environment |
| Octop | `octop-harness` + Octop admin API | Product config, permissions, review UI, agent lifecycle |

> **LLM extraction note:** Installing optional packages does not start extraction automatically. Configure an LLM client and trigger extraction from your host (`MemoryService.extract()` is synchronous — schedule it outside the user reply path and check `failure_reason`). OpenClaw can trigger extraction after capture once `llm.endpoint` and extraction toggles are configured; Hermes `sync_turn()` currently captures raw events only.

---

## Optional dependencies

| Package extra | Purpose |
|---|---|
| `octop-memory` | SQLite + FTS5 core & stdio JSON-RPC bridge (0 dependencies) |
| `octop-memory[cli]` | CLI (`octop-memory`) & OpenClaw setup commands |
| `octop-memory[server]` | Standalone HTTP MCP service (`octop-memory serve`, spaces, tokens, admin API) |
| `octop-memory[postgres]` | PostgreSQL storage backend |
| `octop-memory[langgraph]` | SQLite LangGraph checkpointer |
| `octop-memory[langgraph-postgres]` | PostgreSQL LangGraph checkpointer |

Optional vector search (`Chroma` / `Qdrant`) is experimental and disabled by default; see [FAQ](FAQ) and [Development status](Development-Status).

Full integration contracts live in the repository: [English integration guide](https://github.com/TencentCloud/octop-memory/blob/main/docs/integrations.md) · [中文集成指南](https://github.com/TencentCloud/octop-memory/blob/main/docs/integrations_CN.md).
