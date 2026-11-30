# 常见问题与排错

[English](FAQ) · [首页](Home) · [快速开始](Getting-Started-zh) · [MCP 与终端接入](MCP-and-Clients-zh)

汇总安装、召回、提炼与独立 MCP 服务中最常见的问题。如果这里没有覆盖你的情况，欢迎直接前往 [GitHub Discussions (Q&A)](https://github.com/TencentCloud/octop-memory/discussions/categories/q-a) 提问。

---

### 1. 为什么自动召回（Auto-Recall）返回为空？

优先检查以下 3 点：
1. **自动召回只注入已生效的 `AtomCard` 权威事实**（`v1.0.4+`）。如果库里只有原始 `RawEvent` 对话、还没有通过 `store()` / `memory_save` 写入或通过提炼晋升出 `AtomCard`，自动预取会刻意返回空，避免把普通闲聊当噪音塞进上下文。想查原始对话请使用显式搜索 `memory_search` / `Memory.search()`。
2. **词项覆盖率门槛（`recall.min_token_coverage`）**：开启该阈值（`> 0.0`）后，相关性不足的候选会被拦截以压低误注入。
3. **Namespace 或数据库路径不一致**：确认写入端与读取端使用的是同一个 `namespace` 和同一个数据库文件 / DSN。

### 2. 为什么聊了很多轮，记忆没有自动提炼？

安装 `octop-memory` 不会自带模型密钥或后台定时器：
- **Python SDK**：需要配置 LLM 客户端并在宿主后台显式调度 `MemoryService.extract()`（该方法同步执行，不要阻塞用户回复链路，同时检查返回的 `failure_reason`）。
- **OpenClaw**：确认插件配置里的 `llm.endpoint`、凭据与提炼开关均已打开。
- **Hermes**：当前 `sync_turn()` 仅采集 `RawEvent` 原文，不自动触发提炼。
- **手动直写**：`Memory.store()` / `memory_save` 不依赖任何 LLM，会直接写入生效的 `AtomCard`。

### 3. `octop-memory serve` 返回 HTTP `400` 或 `403` 怎么办？

- **HTTP `400`**：旧客户端配置里残留了 `X-Octop-Agent-Id` 请求头，删除该 Header 即可。
- **HTTP `403`**：检查 Bearer Token（`omcp_…`）是否已被轮换/撤销、是否具备所需权限（`read` / `write` / `review`），或是否传了与 Token 绑定空间不一致的 `X-Octop-Space`。

### 4. 运行 `octop-memory serve` 提示缺少依赖

核心包刻意保持 **0 第三方依赖**，启动独立 HTTP MCP 服务需安装 `[server]` 扩展：

```bash
pip install "octop-memory[server]"
```

### 5. SQLite 报错 `no such module: fts5`

需要 **Python 3.12+** 且内置的 SQLite 编译启用了 **FTS5**。官方 python.org 安装包、`uv python install 3.12`、Homebrew Python 和常见 Docker 镜像均默认支持，可用下面命令验证：

```bash
python3 -c "import sqlite3; c=sqlite3.connect(':memory:'); c.execute('CREATE VIRTUAL TABLE t USING fts5(x)'); print('FTS5 OK')"
```

### 6. ChromaDB / Qdrant 向量检索默认开启吗？

不默认开启。SQLite FTS5 / PostgreSQL 词法检索是默认零依赖路径。Chroma / Qdrant 适配器目前作为实验性可选扩展存在，需要显式初始化并向 `Memory` 注入 `vector_index` 与 `embedding_provider`；仅安装可选依赖不会启用向量检索。

### 7. 如何在不同 SQLite 宿主间迁移记忆？

可使用 CLI 的 JSONL 导入导出或 `.hmpkg` 便携记忆包命令：

```bash
octop-memory --db ./source.sqlite --namespace demo export ./backup.jsonl
# 更多便携包导出、预览与健康检查命令见：
octop-memory --help
```

### 8. 遇到“健忘 / 乱记 / 换种问法搜不到”应该发在哪里？

- 如果你能提供**可复现的脱敏案例**，请直接用 [Bad Case Report 表单](https://github.com/TencentCloud/octop-memory/issues/new?template=bad_case_report.yml) 提交，采纳后会收录进官方 `evals/` 回归集并署名致谢；
- 如果还不确定是 Bad Case 还是配置调优问题，欢迎先发到 [GitHub Discussions](https://github.com/TencentCloud/octop-memory/discussions)，确认后维护者可一键转为跟踪 Issue。
