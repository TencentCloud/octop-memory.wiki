# Contributing and validation

[中文](Contributing-zh) · [Home](Home) · [Getting started](Getting-Started) · [Bad cases & evals](Bad-Cases-and-Evals)

Welcome! We appreciate bug fixes, sanitized bad case reports, host integration examples, documentation improvements, and code PRs.

---

## 5-minute quick path for external contributors

If you are making your first contribution, you do **not** need to read every internal engineering document upfront:

1. **Pick a task** from [`good first issue`](https://github.com/TencentCloud/octop-memory/labels/good%20first%20issue) or [`help wanted`](https://github.com/TencentCloud/octop-memory/labels/help%20wanted) (comment on the issue to claim it so maintainers can assign it to you), or open a thread in [GitHub Discussions](https://github.com/TencentCloud/octop-memory/discussions) for larger proposals.
2. **Set up your environment** (Python 3.12+, SQLite with FTS5, and `uv` — or open in GitHub Codespaces / VS Code Dev Containers via `.devcontainer/devcontainer.json`):
   ```bash
   git clone https://github.com/<your-fork>/octop-memory.git
   cd octop-memory
   git switch -c fix/short-topic origin/develop   # or feature/...
   make install
   make install-hooks
   ```
3. **Implement with a synthetic test**: reproduce the bug or cover the new behavior using synthetic data and a temporary database (`tmp_path`).
4. **Run the local gate**: `make all` (runs ruff format/lint, strict mypy, and pytest).
5. **Open a PR targeting `develop`** with a clear English title and a concise test summary.

> **First-time PRs & internal docs:** External contributors submitting a focused bug fix, test, example, or doc improvement do **not** need to update `docs/agent/*` (`HANDOFF.md`, `PROJECT_MAP.md`, `README_AUDIT.md`) or this bilingual Wiki — maintainers will synchronize internal docs and Wiki pages during review.
>
> **Recognition:** Merged PRs and adopted issue / bad case reports are credited in [`CHANGELOG.md`](https://github.com/TencentCloud/octop-memory/blob/main/CHANGELOG.md), GitHub Release notes, and [`ACKNOWLEDGMENTS.md`](https://github.com/TencentCloud/octop-memory/blob/main/ACKNOWLEDGMENTS.md).

### Bilingual community etiquette

- Issues, Discussions, and Bad Case reports are welcome in **English or Chinese**.
- PR titles use English by default (`fix(cli): ...`, `docs(integrations): ...`, `feat(recall): ...`) so release notes stay consistent.
- Follow the [Code of Conduct](https://github.com/TencentCloud/octop-memory/blob/main/CODE_OF_CONDUCT.md) and never commit `.env`, real user databases, logs, or credentials.

---

## For maintainers & coding agents

Canonical rules live in [`CONTRIBUTING.md`](https://github.com/TencentCloud/octop-memory/blob/main/CONTRIBUTING.md) and [`AGENTS.md`](https://github.com/TencentCloud/octop-memory/blob/main/AGENTS.md). A Wiki summary never overrides repository contracts.

### Choose validation by impact

| Change | Minimum useful evidence |
|---|---|
| Docs / navigation | `uv run pytest tests/test_agent_docs.py tests/test_architecture_boundaries.py -q`, link/anchor check, EN/ZH contract parity |
| Extraction / recall / promotion | Focused behavior tests + `make all`; verify sources, ranking, evidence, budgets, and writes |
| Public reads/writes, schema, SQL, transactions | Same behavior assertions on SQLite and real PostgreSQL (`TEST_POSTGRES_DSN`); confirm PG cases ran (not skipped) |
| RPC, MCP server, plugin hooks/config | Contract tests + plugin checks (`npm ci && npm test && npm run build` for OpenClaw); isolated real-host acceptance |
| Cross-repo interfaces | Link related PRs and release in dependency order: **memory → Harness → Octop** |

### Internal engineering documents (`docs/agent/`)

| Document | Responsibility |
|---|---|
| `PROJECT_MAP.md` | Module entry points, call chains, data & config flows |
| `DECISIONS.md` | Stable ADR numbers, design tradeoffs, supersession |
| `TEST_MATRIX.md` | Focused verification commands & optional environments |
| `KNOWN_RISKS.md` | Unresolved limits, triggers, and mitigations |
| `GLOSSARY.md` | Shared terms and naming boundaries |
| `README_AUDIT.md` | Public claims verified against implementation |
| `HANDOFF.md` | Continuing code work, acceptance criteria, next steps |
