# MCP 与终端接入

[English](MCP-and-Clients) · [首页](Home) · [快速开始](Getting-Started-zh) · [常见问题](FAQ-zh)

从 **`v1.0.7`** 起，`octop-memory[server]` 提供独立的 **Streamable HTTP MCP** 服务，内置记忆空间隔离与按接入端独立签发的 Bearer Token（`omcp_…`）。无需部署完整的 Octop 平台，即可让多个编码终端与 Agent 宿主共享同一份可溯源的长期记忆。

---

## 1. 启动独立 HTTP MCP 服务

```bash
pip install "octop-memory[server]"

# 创建隔离的记忆空间（支持 sqlite 或 postgres）
octop-memory space create my-project --backend sqlite

# 为每个接入端单独签发 Token（明文仅展示一次，服务端仅存 sha256）
octop-memory token create --space my-project --name claude-code --scope read,write
octop-memory token create --space my-project --name cursor --scope read,write

# 启动 HTTP MCP 服务
octop-memory serve --host 127.0.0.1 --port 8790
```

服务暴露的端点：
- `POST /mcp/` — 无状态 Streamable HTTP MCP 入口
- `GET /healthz` — 健康检查与空间计数
- `GET /api/admin/*` — 空间、Token、客户端与会话管理 API

Token 权限范围（`--scope`）：
- `read`：`memory_search`、`memory_get`、`memory_raws`、`memory_candidates`
- `write`：`memory_capture`、`memory_save`
- `review`：`memory_extract`、`memory_promote`、`memory_reject`

完整服务说明见主仓 [`SERVER.md`](https://github.com/TencentCloud/octop-memory/blob/main/SERVER.md)。

---

## 2. 一行安装编码终端 hooks（自动召回 + 会话上报）

通过 `octop-memory-harness` 支持 **Claude Code、Codex、Cursor、Kiro、DSH**：

**macOS / Linux：**

```bash
curl -fsSL https://raw.githubusercontent.com/TencentCloud/octop-memory/main/plugins/harness/install.sh \
  | sh -s -- --url http://127.0.0.1:8790/mcp/ --token omcp_…
```

**Windows PowerShell：**

```powershell
irm https://raw.githubusercontent.com/TencentCloud/octop-memory/main/plugins/harness/install.ps1 -OutFile install.ps1
.\install.ps1 -Url http://127.0.0.1:8790/mcp/ -Token omcp_…
```

实用建议：
- 为每个终端单独签发 Token（配合 `--terminals codex` / `cursor` / `claude-code`），单独轮换或吊销不会影响同空间的其他终端；
- 加 `--project /path/to/repo` 可仅对单个仓库注册；
- 查看实时日志验证生效：`tail -f ~/.claude/hooks-events/octop-hook.log`（提问前出现 `hits=… http=200`，回合结束出现 `imported=N http=200`）。

`develop` 的[终端指南](https://github.com/TencentCloud/octop-memory/blob/develop/plugins/harness/README_CN.md)还介绍了如何通过 Antigravity 的 MCP 主动搜索和回读。Codex 自提取和 Octop 代提取都需要人工批准后才能替换已有记忆。详见 [#96](https://github.com/TencentCloud/octop-memory/pull/96) 和 [#140](https://github.com/TencentCloud/octop-memory/pull/140)。

---

## 3. 通用 Streamable HTTP MCP 手动配置

任意支持 Streamable HTTP MCP 的客户端（Claude Code、Cursor、Windsurf、Cline 或自研宿主）都可以直接连接记忆工具（不装终端 hooks）：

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

> **请求头注意事项：**
> - 仅需携带该空间签发的 `Authorization: Bearer omcp_…` 即可；
> - 如显式传 `X-Octop-Space`，必须与 Token 绑定的空间一致，否则返回 HTTP `403`；
> - 请勿携带旧版 `X-Octop-Agent-Id` 请求头，服务端会直接返回 HTTP `400`。

---

## 4. 其他官方宿主适配器

| 宿主 / 客户端 | 适配器位置 | 说明 |
|---|---|---|
| **OpenClaw** | [`plugins/openclaw/octopmemory`](https://github.com/TencentCloud/octop-memory/tree/main/plugins/openclaw/octopmemory) | 通过 stdio JSON-RPC bridge（`octopmemory-bridge`）运行，支持采集与配置后的提炼 |
| **Hermes** | [`plugins/hermes/octopmemory`](https://github.com/TencentCloud/octop-memory/tree/main/plugins/hermes/octopmemory) | 用 `hermes plugins install TencentCloud/octop-memory/plugins/hermes/octopmemory --ref <40位完整SHA>` 安装；当前 `sync_turn()` 仅采集 raw |
| **Octop** | [`TencentCloud/Octop`](https://github.com/TencentCloud/Octop) | 原生多用户、多 Agent 自托管平台，自带记忆审核台 UI 与管理 API |

详细契约与排错见 [`docs/integrations_CN.md`](https://github.com/TencentCloud/octop-memory/blob/main/docs/integrations_CN.md)。如果你接入了 Windsurf、Cline、Zed、Continue、Dify 或 LangGraph，欢迎到 [Show & Tell (#81)](https://github.com/TencentCloud/octop-memory/discussions/81) 分享配置或提 PR！
