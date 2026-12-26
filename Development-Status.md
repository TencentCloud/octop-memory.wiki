# Development status and open problems

[中文](Development-Status-zh) · [Home](Home) · [Architecture](Architecture) · [Contributing](Contributing)

## On `develop`

[#140](https://github.com/TencentCloud/octop-memory/pull/140) ([f2208aa](https://github.com/TencentCloud/octop-memory/commit/f2208aa7f8cfe25802ef3b91b72c4a47a8267b13)) updates single-user memory review. Codex proposals that change a saved value require approval. Reopen a draft if its evidence changed while you were reviewing it. The previous value stays active until a reviewer confirms a unique, eligible target.

Automatic recall still uses verified facts only. For an authorized history lookup, Python callers can pass `include_evidence=True` and the current conversation IDs to `MemoryService.recall`. At most one untrusted quotation can appear. With the default `fallback` policy, it appears only when no facts were selected. A withdrawal also covers linked replies that survive cleanup. Older archives may lack the records needed to reconstruct exclusions. See the [integration guide](https://github.com/TencentCloud/octop-memory/blob/develop/docs/integrations.md#candidate-evidence). [Issue #109](https://github.com/TencentCloud/octop-memory/issues/109) remains open for additional examples of false conflicts.

[#96](https://github.com/TencentCloud/octop-memory/pull/96) ([7c22a43](https://github.com/TencentCloud/octop-memory/commit/7c22a435b99d34da2bfceed7288984bfc53b9ddb)) adds the bilingual pull request template, a [Dev Container](https://github.com/TencentCloud/octop-memory/blob/develop/.devcontainer/devcontainer.json) and [terminal setup instructions](https://github.com/TencentCloud/octop-memory/blob/develop/plugins/harness/README.md). Welcome messages and merge acknowledgements use the PR title to choose which language appears first.

These changes are on the integration branch. Check [releases](https://github.com/TencentCloud/octop-memory/releases) for package availability.

## Earlier development notes

The earlier notes below used **v1.0.3** as their release baseline. They record what was open at the time of each change.

## Terminal client installer

[PR #47](https://github.com/TencentCloud/octop-memory/pull/47) merged into `develop` as `87e7d97`. `plugins/harness` (package `octop-memory-harness`) registers recall and capture hooks for Claude Code, Codex, Cursor, Kiro, and DSH. The client parses transcripts locally and calls `memory_capture(events=...)` on an Octop memory MCP. DSH loads the native plugin `dsh-octop-memory`. The install scripts are on `develop`; `main` does not contain them, and no release publishes this package yet.

Commands and host directories: [English integration guide](https://github.com/TencentCloud/octop-memory/blob/develop/docs/integrations.md#terminal-clients) · [中文](https://github.com/TencentCloud/octop-memory/blob/develop/docs/integrations_CN.md#终端客户端).

## Recall work

| Problem or plan | State | Scope and acceptance | Next step |
|---|---|---|---|
| Serialized images occupy explicit raw memory search slots | Open for review and unreleased in [Memory PR #54](https://github.com/TencentCloud/octop-memory/pull/54) | SQLite and PostgreSQL match and rank caption text before limiting results. Image-only events occupy no result slots. Existing raw records and full path reads are preserved. Hosts run `octop-memory db upgrade-index` during upgrade for existing stores. Pending stores keep capturing turns and return an upgrade notice with available search hits. Verified on old SQLite and PostgreSQL 16 stores. | Review the library PR. The companion tool safeguard and compatibility test are in [Harness PR #291](https://github.com/TencentCloud/octop-harness/pull/291). Tracks [Octop issue #2989](https://github.com/TencentCloud/Octop/issues/2989). |
| Ordinary conversation enters automatic context through raw fallback | [PR #41](https://github.com/TencentCloud/octop-memory/pull/41), merged into develop; unreleased | Develop automatic injection gathers canonical Atom facts only, including optional vector Atom hits. No Atom match returns empty. Raw, page, and host-file results remain available through explicit search. No new model call or historical deletion. | Release and consumer adoption remain separate steps; v1.0.3 does not include this change. |
| Existing atoms can be unrelated to the current task | [#56](https://github.com/TencentCloud/octop-memory/pull/56) merged into `develop` with an optional coverage floor. [#65](https://github.com/TencentCloud/octop-memory/pull/65) is open for review. | The default floor is zero. #65 filters candidates before entity caps, deduplication, and raw fallback, accounts for resolved project names and numeric terms, and separates cached result limits. Local MCP checks passed on SQLite and PostgreSQL 16. | Review #65. Evaluate thresholds with both useful and irrelevant results from the intended workload. |
| Truth confidence and long-term value are coupled | Planned; not implemented in PR #41 | Judge durable value before confidence/importance. Keep reusable preferences, constraints, decisions, tasks, and lessons; ordinary conversational detail can remain raw evidence. Review prompts that encourage increasing importance to preserve a candidate. | Assess reuse of the existing extraction call before adding model work. |
| Evaluation lacks representative negative queries | Planned; not implemented in PR #41 | Add casual acknowledgements and unrelated same-entity/time examples; measure unwanted injection while retaining useful fact recall. | Extend synthetic positive/negative evaluation. |

The coverage floor measures lexical overlap. Assessing the lasting value of stored facts and measuring useful paraphrases remain open work.

## Explicit remember classification

The released v1.0.3 manual-save path hardcodes Candidate type to Fact. [Memory PR #42](https://github.com/TencentCloud/octop-memory/pull/42) merged into develop as 70d9cdf on 2026-11-06; its API is not released yet. [Harness PR #235](https://github.com/TencentCloud/octop-harness/pull/235) remains open against develop and waits for a supporting memory release before its dependency bump and merge.

`Memory.store(kind=...)` / `MemoryService.save(kind=...)` accept Fact, Preference, Decision and Task. The current conversation model selects `memory_save(..., kind=...)` in its existing tool call; no extra classification model call is added. Omission retains Fact; kind is separate from topic/entity type. Preserve raw evidence, user provenance, transaction rollback and existing background review scheduling. Reject invalid kinds and direct ConflictCandidate promotion. Historical facts remain unchanged; saving a Task does not schedule a reminder.

Local gates: memory **1640 passed, 4 environment/optional skips**; Harness **1989 passed, 28 optional/environment skips**, both with clean formatting/lint/type checks and the changed source loaded. Dedicated SQLite/real-PostgreSQL classification checks: **22 passed, no skips**; focused real-source Harness tests: **83 passed**. Regressions failed before the fix. Real released memory v1.0.3 retains legacy Fact saving and rejects typed saves with an upgrade message, without a silent Fact fallback. Deterministic tests do not establish the actual conversation model's classification accuracy.

Online Actions pass for memory Python 3.12/3.13 and both Harness jobs (released dependencies and the separate classified-memory source contract). The same 83 focused tests pass with the released and changed library; the source job pins memory commit be59cd2 and asserts the new API exists. The first memory 3.12 run returned empty in an existing PG Atom-only test; an unchanged rerun passed. Its cause is unverified and is not attributed to this classification fix or treated as a resolved timeout issue.

Agreed release relay: wait for the next actual memory package containing #42 (do not invent its version); bump the memory minimum and lockfile in Harness, replace the temporary source-pin CI with the released dependency, validate and merge #235; release that Harness version; then bump Harness/direct-memory dependencies in an Octop integration PR, validate and merge it. Octop adoption is not complete merely because the library merged. Current Octop develop declares harness>=1.0.8 and memory>=1.0.3. No additional merge or package publication is performed by this status update. See [ADR-045](https://github.com/TencentCloud/octop-memory/blob/70d9cdf2384b9b7d0b878f77f29a0d4454b64040/docs/agent/DECISIONS.md#adr-045-caller-selected-explicit-save-kinds-accepted-unreleased), [HANDOFF](https://github.com/TencentCloud/octop-memory/blob/70d9cdf2384b9b7d0b878f77f29a0d4454b64040/docs/agent/HANDOFF.md#explicit-remember-classification) and [test matrix](https://github.com/TencentCloud/octop-memory/blob/70d9cdf2384b9b7d0b878f77f29a0d4454b64040/docs/agent/TEST_MATRIX.md).

## Pre-1.0 PostgreSQL memory recovery

[PR #48](https://github.com/TencentCloud/octop-memory/pull/48) merged into `develop` as `50127ac`. It recovers long-term memory and namespaced metadata left in `harness_memory` by versions 0.9.6–0.9.11. An empty current namespace copies on open. A namespace with new data uses the explicit status and merge APIs, with a dry run by default. The source schema stays intact. [Octop #2960](https://github.com/TencentCloud/Octop/pull/2960) tracks the related change to report PostgreSQL orphan checkpoints.

[CI on af95446](https://github.com/TencentCloud/octop-memory/actions/runs/43357783064) passed on Python 3.12 and 3.13, each with 1622 tests passed and 11 skipped. Both ran the manual-document deduplication tests and all 27 legacy-schema tests. The open-source scan also passed. The earlier empty recall did not recur in this run.

The earlier failure entered the atom timeout path, which has at most 50 ms within the 200 ms recall budget. The stabilized deduplication test uses a fixed elapsed clock and real SQLite retrieval. Production budgets and independent deadline coverage are unchanged. The cause of the intermittent delay and its relationship to the migration branch remain unconfirmed. See the [validation record](https://github.com/TencentCloud/octop-memory/blob/af954462c9725d96ff5ee4cc4bcd479d926219c1/docs/agent/HANDOFF.md#pre-10-postgresql-schema-recovery).

## PostgreSQL checkpoint retention

[Memory PR #49](https://github.com/TencentCloud/octop-memory/pull/49) and [Harness PR #262](https://github.com/TencentCloud/octop-harness/pull/262) are draft PRs targeting `develop`. PostgreSQL retention requires a caller-verified thread ID and an offline window for that thread across all hosts. Scheduled pruning skips shared PostgreSQL tables. Explicit removal of completed task-scoped subgraphs preserves persistent subgraphs and replays the messages DeltaChannel when needed. [Octop #2960](https://github.com/TencentCloud/Octop/pull/2960) covers orphan reporting.

Local gates used temporary PostgreSQL 16: memory 1,631 passed and 12 skipped, Harness 2,076 passed and 17 skipped. In a synthetic split-database test, another agent and an unregistered thread stayed intact. Pruning followed by `VACUUM FULL` reduced the three checkpoint tables from 6.21 MiB to 1.59 MiB. Release the memory API before adopting it in a released host.

## Validation and host boundaries

PR #41 records a passing local format/lint/strict-mypy/full-test gate, including real PostgreSQL 16; targeted SQLite/PostgreSQL source-isolation checks; real Harness source integration; and OpenClaw plugin tests/type checking/build. See its [test plan](https://github.com/TencentCloud/octop-memory/pull/41) and [HANDOFF](https://github.com/TencentCloud/octop-memory/blob/develop/docs/agent/HANDOFF.md#atom-only-automatic-recall) for exact results and skipped environments.

Real Hermes installation E2E and live OpenClaw hooks remain separate acceptance work. Hermes currently captures raw without automatically extracting/promoting it; with the develop policy its prefetch remains empty until canonical atoms exist. Real Chroma/Qdrant validation is also still missing.

## Documentation state and maintenance

[PR #40](https://github.com/TencentCloud/octop-memory/pull/40) merged into **develop**. Its English engineering documents and bilingual integration guides are available there; this does not change the v1.0.3 runtime baseline.

Update the corresponding Wiki pages in the same work session whenever `docs/` changes issue descriptions, status, known risks, or development plans. Keep English/Chinese pages aligned, cite the source Issue/PR/revision, and distinguish proposed, merged, and released behavior. PR titles use English by default.

Sources: [develop project map](https://github.com/TencentCloud/octop-memory/blob/develop/docs/agent/PROJECT_MAP.md), [risk register](https://github.com/TencentCloud/octop-memory/blob/develop/docs/agent/KNOWN_RISKS.md), [HANDOFF](https://github.com/TencentCloud/octop-memory/blob/develop/docs/agent/HANDOFF.md), and [PR #41](https://github.com/TencentCloud/octop-memory/pull/41). Repository documents remain the source of truth; the Wiki does not schedule or implement the listed plans.
