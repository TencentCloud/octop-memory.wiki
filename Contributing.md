# Contributing and validation

[中文](Contributing-zh) · [Home](Home) · [Getting started](Getting-Started) · [Architecture](Architecture)

## Start a focused change

Read the repository's [AGENTS.md](https://github.com/TencentCloud/octop-memory/blob/main/AGENTS.md) and [CONTRIBUTING.md](https://github.com/TencentCloud/octop-memory/blob/main/CONTRIBUTING.md) before editing. They govern contributions. [PR #40](https://github.com/TencentCloud/octop-memory/pull/40) merged the consolidated English versions into develop; consult the target branch for development rules. A Wiki explanation does not override repository policy.

Use Python 3.12+, SQLite with FTS5, and uv:

```bash
git clone https://github.com/TencentCloud/octop-memory.git
cd octop-memory
git switch develop
git switch -c feature/your-change
make install
make install-hooks
make all
```

Use `fix/*` for fixes. Use English PR titles by default unless another language was explicitly requested. Feature/fix PRs target `develop`; `main` is the production/release branch. `make all` runs formatting, lint, strict mypy, and pytest, and formatting may rewrite files. The pre-commit hook runs the gate.

Before implementation, describe the actual/expected behavior or user scenario, scope, compatibility, minimal reproduction, and acceptance criteria in the Issue/PR. Identify the primary repository using the [ownership guide](Architecture), inspect actual callers, and preserve unrelated worktree changes.

## Choose validation by impact

| Change | Minimum useful evidence |
|---|---|
| Docs/navigation | Links and anchors, public claims checked against code, language-pair commands/contracts aligned; repository documentation checks when applicable |
| Extraction/recall/promotion | Focused behavior tests plus the repository gate; state changes to sources, ranking, evidence, budgets, and resulting writes |
| Public reads/writes, schema, SQL, transactions, backend contract | Same behavior assertions for SQLite and real PostgreSQL via `TEST_POSTGRES_DSN`; confirm relevant PG cases actually ran |
| RPC, plugin hooks/configuration | Contract tests and plugin checks; real-host install, I/O, lifecycle, and prompt-injection acceptance in an isolated environment |
| Harness lifecycle/model/config forwarding | Harness tests with the actual new memory revision, then consuming-host acceptance when affected |
| Octop UI/API/settings | Permission and API/UI tests plus verification that stored settings reach the live Harness/memory path |
| Checkpoint/migration/cleanup | Reader compatibility, backup/restore and pause/resume coordination; audit Octop's existing direct table consumers |

A green memory suite is not cross-repository acceptance. Record loaded package versions/source revisions, commands, failures, skips, and remaining environment limits. Mock vector tests and skipped PostgreSQL/real-host cases are not live integration evidence. Use synthetic data and temporary databases.

When new public interfaces cross repositories, link the related PRs and release in dependency order: **memory → Harness → Octop**, as needed. Update consumer dependency declarations/lockfiles and verify the installed version. Local source integration alone does not deliver a fix to released users.

## Maintain the engineering record

Use the existing versioned documents rather than adding a document for every task:

| Document | What belongs there |
|---|---|
| `docs/agent/PROJECT_MAP.md` | Modules, call chains, data/configuration flow |
| `docs/agent/DECISIONS.md` | Durable tradeoffs and stable ADR/supersession relationships |
| `docs/agent/TEST_MATRIX.md` | Validation commands and required environments |
| `docs/agent/KNOWN_RISKS.md` | Unresolved code gaps, limits, mitigations |
| `docs/agent/GLOSSARY.md` | Shared terms |
| `docs/agent/README_AUDIT.md` | Public claims against implementation |
| `docs/agent/HANDOFF.md` | Active work, validation, unresolved items, next steps |

Routine wording, links, styling, or build maintenance does not need a new ADR or engineering activity log. If runtime behavior/data contracts change, update the documents that own those facts. Keep completed task details in PR/Issue/Git history.

## Documentation languages and Wiki updates

The repository keeps **AGENTS.md, CONTRIBUTING.md, and docs/agent/ in English**, and **README/integration guides in English and Chinese**. Maintain technical identifiers, examples, defaults, and limitations consistently across language pairs. PR #40 is merged into develop.

Whenever `docs/` changes issue descriptions, status, known risks, or development plans, synchronize the corresponding GitHub Wiki pages in the same work session:

1. Read the changed versioned documents and actual Issue/PR state; identify affected Wiki pages, including [Development status](Development-Status).
2. Update both language versions together, including examples and capability limits.
3. Distinguish proposed, merged, and released behavior. Link the source PR/revision for pending work; update the released baseline only after a release.
4. Verify navigation, sources, and state; name the source PR/revision in the Wiki commit and report any synchronization blocked by access.

There is no automatic synchronization job. Wiki edits publish directly with their own Git history, separately from code PRs. Keep credentials, real memory records, database/WAL files, exports, and personal operations details out of public documentation. Report vulnerabilities through [SECURITY.md](https://github.com/TencentCloud/octop-memory/blob/main/SECURITY.md).

Sources: [develop AGENTS](https://github.com/TencentCloud/octop-memory/blob/develop/AGENTS.md), [contribution guide](https://github.com/TencentCloud/octop-memory/blob/develop/CONTRIBUTING.md), [test matrix](https://github.com/TencentCloud/octop-memory/blob/develop/docs/agent/TEST_MATRIX.md), and [PR #41 policy update](https://github.com/TencentCloud/octop-memory/pull/41). Runtime baseline: v1.0.3; see [Development status](Development-Status) for pending changes.
