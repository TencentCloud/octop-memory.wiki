# FAQ & troubleshooting

[中文](FAQ-zh) · [Home](Home) · [Getting started](Getting-Started) · [MCP & clients](MCP-and-Clients)

Answers to the most common setup, recall, extraction, and MCP server questions. Still stuck? Ask in [GitHub Discussions (Q&A)](https://github.com/TencentCloud/octop-memory/discussions/categories/q-a).

---

### 1. Why did automatic prompt recall return empty?

Check three things first:
1. **Only canonical `AtomCard` facts are eligible for automatic recall** (since `v1.0.4+`). If you only captured `RawEvent` messages and have not stored or promoted any `AtomCard` yet, automatic prefetch intentionally returns empty rather than injecting raw chat noise. Use explicit `memory_search` / `Memory.search()` to search raw logs.
2. **Minimum token coverage floor (`recall.min_token_coverage`)**: When enabled (`> 0.0`), results below the token coverage threshold are dropped to prevent irrelevant noise injection.
3. **Namespace mismatch**: Ensure your writer (`store` / `capture`) and reader (`recall`) point to the exact same `namespace` and database path/DSN.

### 2. Why are memories not being extracted automatically?

Installing `octop-memory` does not configure an LLM or background scheduler automatically:
- **Python SDK**: Configure an LLM client and explicitly call `MemoryService.extract()` on a background worker (it is synchronous — do not block the user reply path; inspect `failure_reason` on the result).
- **OpenClaw**: Verify `llm.endpoint`, credentials, and extraction toggles are enabled in your plugin config.
- **Hermes**: `sync_turn()` currently captures `RawEvent` records only and does not trigger extraction automatically.
- **Manual save**: `Memory.store()` / `memory_save` works without any LLM and writes an active `AtomCard` immediately.

### 3. `octop-memory serve` returns HTTP `400` or `403`

- **HTTP `400`**: Remove the legacy `X-Octop-Agent-Id` header from older client configs.
- **HTTP `403`**: Either the bearer token (`omcp_…`) was rotated/revoked, lacks the required scope (`read` / `write` / `review`), or an optional `X-Octop-Space` header does not match the space bound to that token.

### 4. `octop-memory serve` fails with a missing dependency error

The core package intentionally has **0 runtime dependencies**. Install the server extra:

```bash
pip install "octop-memory[server]"
```

### 5. SQLite reports `no such module: fts5`

`octop-memory` requires **Python 3.12+** compiled against SQLite with **FTS5** enabled. Standard python.org installers, `uv python install 3.12`, Homebrew Python, and official Linux/Docker images include FTS5. Verify with:

```bash
python3 -c "import sqlite3; c=sqlite3.connect(':memory:'); c.execute('CREATE VIRTUAL TABLE t USING fts5(x)'); print('FTS5 OK')"
```

### 6. Are ChromaDB / Qdrant vector indexes enabled by default?

No. Lexical retrieval (SQLite FTS5 / PostgreSQL) is the default and requires zero extra services. Optional `Chroma` / `Qdrant` adapters exist as experimental opt-in interfaces and require injecting both `vector_index` and `embedding_provider` into `Memory`. Installing optional dependencies alone does not turn vector retrieval on.

### 7. How do I move memories from one SQLite host to another?

Use the CLI portable package commands (`.hmpkg`) or JSONL export/import:

```bash
octop-memory --db ./source.sqlite --namespace demo export ./backup.jsonl
# Or inspect / verify portable bundles with:
octop-memory --help
```

### 8. Where should I report a "forgot / misremembered / noisy recall" case?

- If you have a **reproducible sanitized example**, use the [Bad Case Report form](https://github.com/TencentCloud/octop-memory/issues/new?template=bad_case_report.yml) so we can turn it into an official regression test (`evals/`) and credit you.
- If you are unsure whether it is a bug or a tuning/configuration question, start a thread in [GitHub Discussions](https://github.com/TencentCloud/octop-memory/discussions) first.
