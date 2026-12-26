# MCP & client integrations

[中文](MCP-and-Clients-zh) · [Home](Home) · [Getting started](Getting-Started) · [FAQ](FAQ)

Since **`v1.0.7`**, `octop-memory[server]` ships a standalone **Streamable HTTP MCP** service with isolated memory spaces and per-client bearer tokens (`omcp_…`). Multiple coding terminals and agent hosts can read and write the same auditable long-term memory without running the full Octop platform.

---

## 1. Start the standalone HTTP MCP service

```bash
pip install "octop-memory[server]"

# Create an isolated space (sqlite or postgres)
octop-memory space create my-project --backend sqlite

# Issue one token per client installation (tokens are shown once and stored as sha256)
octop-memory token create --space my-project --name claude-code --scope read,write
octop-memory token create --space my-project --name cursor --scope read,write

# Start the HTTP MCP server
octop-memory serve --host 127.0.0.1 --port 8790
```

Endpoints exposed:
- `POST /mcp/` — stateless Streamable HTTP MCP
- `GET /healthz` — liveness + space count
- `GET /api/admin/*` — spaces, tokens, clients, session exchange

Token scopes:
- `read`: `memory_search`, `memory_get`, `memory_raws`, `memory_candidates`
- `write`: `memory_capture`, `memory_save`
- `review`: `memory_extract`, `memory_promote`, `memory_reject`

Full server specification: [`SERVER.md`](https://github.com/TencentCloud/octop-memory/blob/main/SERVER.md).

---

## 2. One-line terminal installer (auto-recall + capture hooks)

Supports **Claude Code, Codex, Cursor, Kiro, and DSH** via `octop-memory-harness`:

**macOS / Linux:**

```bash
curl -fsSL https://raw.githubusercontent.com/TencentCloud/octop-memory/main/plugins/harness/install.sh \
  | sh -s -- --url http://127.0.0.1:8790/mcp/ --token omcp_…
```

**Windows PowerShell:**

```powershell
irm https://raw.githubusercontent.com/TencentCloud/octop-memory/main/plugins/harness/install.ps1 -OutFile install.ps1
.\install.ps1 -Url http://127.0.0.1:8790/mcp/ -Token omcp_…
```

Tips:
- Issue a **separate token** for each client installation (`--terminals codex` / `--terminals cursor` / `--terminals claude-code`) so you can rotate or revoke one terminal without affecting others.
- Use `--project /path/to/repo` to scope registration to a single repository.
- Check live hook logs: `tail -f ~/.claude/hooks-events/octop-hook.log` (`hits=… http=200` on prompt recall, `imported=N http=200` on stop capture).

On `develop`, the [terminal guide](https://github.com/TencentCloud/octop-memory/blob/develop/plugins/harness/README.md) also covers explicit MCP search and readback with Antigravity. In both Codex review modes, a proposed replacement waits for approval. See [#96](https://github.com/TencentCloud/octop-memory/pull/96) and [#140](https://github.com/TencentCloud/octop-memory/pull/140).

---

## 3. Manual Streamable HTTP MCP config (generic clients)

Any MCP client that supports Streamable HTTP (such as Claude Code, Cursor, Windsurf, Cline, or custom MCP hosts) can connect directly to the memory tools without installing terminal hooks:

```json
{
  "mcpServers": {
    "octop-memory": {
      "type": "http",
      "url": "http://127.0.0.1:8790/mcp/",
      "headers": {
        "Authorization": "Bearer omcp_…"
      }
    }
  }
}
```

> **Header notes:**
> - Clients only need the `Authorization: Bearer omcp_…` token bound to that space.
> - Optional `X-Octop-Space` must match the token's bound space (otherwise the server returns HTTP `403`).
> - Do **not** send legacy `X-Octop-Agent-Id` headers (the server rejects them with HTTP `400`).

---

## 4. Other official adapters

| Client / Host | Adapter location | Notes |
|---|---|---|
| **OpenClaw** | [`plugins/openclaw/octopmemory`](https://github.com/TencentCloud/octop-memory/tree/main/plugins/openclaw/octopmemory) | Runs via stdio JSON-RPC bridge (`octopmemory-bridge`), supports capture & configured extraction |
| **Hermes** | [`plugins/hermes/octopmemory`](https://github.com/TencentCloud/octop-memory/tree/main/plugins/hermes/octopmemory) | Install via `hermes plugins install TencentCloud/octop-memory/plugins/hermes/octopmemory --ref <40-char-SHA>`; `sync_turn()` currently captures raw only |
| **Octop** | [`TencentCloud/Octop`](https://github.com/TencentCloud/Octop) | Native multi-user, multi-agent platform with review UI & management API |

Detailed host contracts and troubleshooting live in [`docs/integrations.md`](https://github.com/TencentCloud/octop-memory/blob/main/docs/integrations.md). Want to add your favorite client (Windsurf, Cline, Zed, Continue, Dify, LangGraph)? Share it in [Show & Tell (#81)](https://github.com/TencentCloud/octop-memory/discussions/81) or open a PR!
