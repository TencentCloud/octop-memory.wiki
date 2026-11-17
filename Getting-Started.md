# Getting started

[中文](Getting-Started-zh) · [Home](Home) · [Architecture](Architecture) · [Contributing](Contributing)

## Start with the library

Use Python 3.12+ and SQLite with FTS5. The core has no third-party runtime dependencies. Manual storage and lexical recall need no LLM.

```bash
pip install octop-memory
```

Run this in a scratch directory; it creates `demo.sqlite`:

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

Search a term present in the stored text for this minimal FTS example. `Memory.recall()` returns fact-backed tree leaves; `Memory.search()` searches archived conversation messages. `MemoryService.recall()` builds prompt context with source selection, ranking, deduplication, and budgets. These APIs have different contracts.

## Choose an integration

| Host | Entry point | What the host supplies |
|---|---|---|
| Python application | `Memory` + `MemoryService` | Identities, LLM implementation, call timing, background workers, resource lifecycle |
| Other language / separate process | stdio `octopmemory-bridge` | Line-delimited JSON-RPC, process lifecycle, configuration |
| OpenClaw | `@octop-memory/openclaw` | Plugin registration, memory slot, hooks, model configuration |
| Hermes | `plugins/hermes/octopmemory` | Provider selection and installation into Hermes' actual Python environment |
| Coding terminals | `plugins/harness` (`octop-memory-harness`) | Claude Code, Codex, Cursor, Kiro, and DSH hooks that call an Octop memory MCP. Merged into develop in [PR #47](https://github.com/TencentCloud/octop-memory/pull/47); not on `main` yet |
| Octop | `octop-harness` integration plus Octop management APIs | Product configuration, permissions, HTTP/UI, agent lifecycle |

Installing a model dependency does not start extraction. Configure a usable LLM **and** make the host invoke extraction. Python `MemoryService.extract()` is synchronous; schedule it outside the reply path. Inspect `failure_reason` and stage results as well as transport errors.

OpenClaw can extract after capture when its hook, extraction switch, and `llm.endpoint` are configured. The current Hermes provider's `sync_turn()` captures raw events only; it does not invoke extraction. Hermes' `profile` does not expand OpenClaw's TypeScript profile defaults.

For commands, supported fields, troubleshooting, and rename migration, use the develop integration guides: [English](https://github.com/TencentCloud/octop-memory/blob/develop/docs/integrations.md) and [中文](https://github.com/TencentCloud/octop-memory/blob/develop/docs/integrations_CN.md). PR #40 merged these guides into develop; use version-matched documentation for an installed release. [Development status](Development-Status) distinguishes pending recall changes from released behavior.

## Storage and optional capabilities

| Install | Capability |
|---|---|
| `octop-memory` | SQLite core and JSON-RPC bridge |
| `octop-memory[cli]` | CLI and OpenClaw setup commands |
| `octop-memory[postgres]` | PostgreSQL memory backend |
| `octop-memory[langgraph]` | SQLite LangGraph checkpointer |
| `octop-memory[langgraph-postgres]` | PostgreSQL LangGraph checkpointer |

Choose a deliberate namespace and backend location. Keep database credentials in deployment configuration. The memory namespace and LangGraph `checkpoint_ns` are different identities.

Chroma/Qdrant adapters are optional indexes, not replacements for SQLite/PostgreSQL; current tests use fake/mock implementations, so live vector-service compatibility is unverified. The dashboard currently requires a source checkout; its modules are excluded from the wheel.

Portable `.hmpkg` packages contain memory data. Keep them and runtime databases out of source control. Existing installations should follow the integration guide's migration procedure; package installation alone does not move old data or configuration.

## Verify the complete path

Use synthetic conversation data and the exact configured namespace/database. Verify capture first, then extraction and Candidate/Atom results, tool search/read, and actual prompt injection. A successful doctor/probe or a search hit alone does not prove that an agent received the memory.

Sources: [released README](https://github.com/TencentCloud/octop-memory/blob/main/README.md), [public API example](https://github.com/TencentCloud/octop-memory/blob/main/examples/basic_usage.py), [v1.0.3 Service](https://github.com/TencentCloud/octop-memory/blob/dccc47c91ae26c39c7aec24052443e6ebc73c1f6/src/octop_memory/service.py), and [develop integration guide](https://github.com/TencentCloud/octop-memory/blob/develop/docs/integrations.md). Runtime baseline: v1.0.3; PR #40 is merged into develop, and PR #41 remains pending.
