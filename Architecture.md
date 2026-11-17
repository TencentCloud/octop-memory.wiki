# Architecture and repository ownership

[中文](Architecture-zh) · [Home](Home) · [Getting started](Getting-Started) · [Contributing](Contributing)

## Project role

`octop-memory` is a reusable runtime memory foundation, independently usable and releasable as a Python library, CLI, and JSON-RPC bridge. It is more than a project-generation scaffold. It must work without an Octop installation or neighboring repository checkouts.

```text
Octop product ──→ octop-harness agent runtime ──→ octop-memory
      └────────→ memory-management APIs ────────→ octop-memory

Other Python / JSON-RPC hosts ─────────────────→ octop-memory
```

Production memory code must not import the upper two repositories. A symptom in the Octop UI may originate in any layer; trace the call before choosing where to fix it.

## Which repository owns the change?

| Behavior | Primary owner | Related work |
|---|---|---|
| Capture policy, extraction batches/results, promotion, evidence, conflicts, recall sources/ranking/budgets | **octop-memory** | Check public API/result consumers in Harness and Octop; keep algorithms shared. |
| When to capture/extract, prompt injection and replay, memory-tool binding, background review/maintenance, resource reuse and shutdown | **octop-harness** | Call memory APIs; involve Octop when switches or persisted product settings change. |
| Auxiliary-model selection/fallback, provider adaptation, retries/timeouts, configuration forwarding for Octop agents | **octop-harness** | Octop owns settings UI/storage/mapping; memory owns the generic LLM protocol and algorithm budgets. |
| USER.md/MEMORY.md session loading, runtime instructions, agent file-write protection | **octop-harness** | Octop owns user editing, file saving, owner permissions; memory owns semantic reconciliation and recall suppression. |
| Memory settings, HTTP/CLI, review UI, permissions, backups/restore coordination, proactive reminder product flows | **Octop** | Use Harness configuration and public memory APIs; coordinate pause/resume around storage maintenance. |
| Schema, SQL, namespaces, checkpoint encoding, migrations, generic storage maintenance | **octop-memory** | Audit Harness lifecycle and Octop's existing direct database readers and backup/restore tools. |
| OpenClaw/Hermes hooks, tool schemas, install/configuration translation | **octop-memory `plugins/<host>/`** | Reuse the shared library runtime; these adapters do not require Harness or Octop. |
| Claude Code, Codex, Cursor, Kiro, and DSH recall/capture hooks | **octop-memory `plugins/harness`** | Call an Octop memory MCP with a user token. Parse transcripts locally. DSH uses the native plugin `dsh-octop-memory`. Merged into develop in [PR #47](https://github.com/TencentCloud/octop-memory/pull/47); not published from `main`. |

For example, wrong fact ranking belongs in memory; extraction not triggered after idle belongs in Harness; an incorrectly persisted extraction switch belongs in Octop. A USER.md conflict can require all three: product editing in Octop, fresh-file loading/background scheduling in Harness, and semantic retirement/review in memory.

## Find the code

Paths below are relative to each repository's `src/` unless shown otherwise.

| Repository | Entry points |
|---|---|
| [octop-memory](https://github.com/TencentCloud/octop-memory) | `octop_memory/core.py`, `service.py`, `application/runtime.py`, `pipeline/`, `storage/backends/`, `operations/`; root `plugins/` |
| [octop-harness](https://github.com/TencentCloud/octop-harness) | `octop_harness/memory/runtime.py`, `store.py`, `llm_client.py`; `middleware/memory.py`, `memory_recall.py`, `filesystem_guard.py`; `builtin/tools/memory_tools.py`; `config/__init__.py`, `agent.py` |
| [Octop](https://github.com/TencentCloud/Octop) | `octop/infra/agents/manager.py`, `infra/agents/memory/`; `api/common/memory_client.py`; `api/routers/memory*.py`, `agent_files.py`; root `dashboard/src/pages/Agent/Memory/` |

The two `MemoryRuntime` classes differ: memory's `application.runtime.MemoryRuntime` is host-neutral orchestration; Harness' `memory.runtime.MemoryRuntime` assembles agent models, tools, middleware, and resources.

## Data and call flow

```text
RawEvent ──extraction──→ Candidate ──promotion──→ AtomCard ──regeneration──→ EntityPage
    └──episode extraction──→ Episode                └──atom_id──→ tree leaf
```

`AtomCard` is the canonical fact. Tree leaves reference it; the tree is an organization view, not an independent recall source. Episode extraction is a parallel path. Journal records selected decisions rather than every mutation. Manual `Memory.store()` directly creates the evidence/candidate/fact/leaf chain without an LLM.

`MemoryService` and the JSON-RPC `Bridge` share application orchestration. Pipeline/storage/domain must not depend on adapters, and backend SQL belongs in storage. `MemoryService.recall()` also calls the prompt pipeline directly: tool-search configuration and prompt-recall configuration must be checked separately.

Typed explicit saves merged into memory develop in [PR #42](https://github.com/TencentCloud/octop-memory/pull/42); the host change is tracked in [Harness PR #235](https://github.com/TencentCloud/octop-harness/pull/235). They add caller-selected `kind=Fact/Preference/Decision/Task` to `store`/`save` and the remember tool, preserving Candidate type without another model call. Omission remains Fact; kind is independent of topic/entity type. No schema migration or historical reclassification. Memory #42 is merged but unreleased; Harness #235 remains open until a supporting memory release is available for its dependency bump. The released v1.0.3 API lacks this keyword. See [Development status](Development-Status#explicit-remember-classification) for validation and release order.

## Recall policy and pending work

The released v1.0.3 pipeline can fall back to raw conversations. [PR #41](https://github.com/TencentCloud/octop-memory/pull/41), merged into develop but not released, restricts automatic injection to Atom-only with no raw/page fallback; explicit tools retain multi-source search. Optional vector hits still resolve to canonical atoms. It adds no model call or historical deletion.

Relevance admission, independent durable-value checks, and negative-query evaluation remain planned work. Existing low-value or off-topic atoms are not solved by source restriction. See [Development status](Development-Status) for acceptance and release boundaries.

## Contracts to preserve

- Runtime incremental extraction persists Candidates and the durable cursor atomically, then advances in-memory progress. Promotion, page regeneration, and Episode stages have separate outcomes. Lower-level extractor failure semantics are different.
- Automatic page regeneration checks the snapshot's `mutation_version` atomically; failed guards cannot fall back to unconditional writes. Legacy low-level calls without an expected version remain supported.
- `save()` stores and notifies a nonblocking scheduler. A host worker calls synchronous `review_new_memory()`. Current manual files govern reconciliation; the actual chat snapshot governs recall deduplication. Do not substitute one for the other.
- Runtime-error exclusion uses structured `payload.octop_runtime_error=true` provenance, not intent keywords. Explicit saves and manual approvals retain their provenance protection.
- SQLite and PostgreSQL are supported memory backends. Memory namespaces differ from `checkpoint_ns`; optional vector stores and the host-file SQLite index have separate roles.

## Current validation boundaries

Real Chroma/Qdrant integration remains unverified. PostgreSQL GC has an existing capability gap; SQLite checkpoint deduplication/pruning explicitly rejects PostgreSQL. Hermes currently constructs SQLite and captures without automatic extraction; its shutdown does not guarantee completion of all slow work or close the memory backend. Host-file indexing produces snapshots, not completed semantic review. See the versioned risk register before depending on these behaviors.

Sources: [v1.0.3 code](https://github.com/TencentCloud/octop-memory/tree/dccc47c91ae26c39c7aec24052443e6ebc73c1f6/src/octop_memory), [develop project map](https://github.com/TencentCloud/octop-memory/blob/develop/docs/agent/PROJECT_MAP.md), [pending recall risk register](https://github.com/TencentCloud/octop-memory/blob/develop/docs/agent/KNOWN_RISKS.md), and [PR #41](https://github.com/TencentCloud/octop-memory/pull/41). PR #40 merged documentation into develop; consult actual consuming revisions for runtime behavior.
