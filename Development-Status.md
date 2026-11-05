# Development status and open problems

[中文](Development-Status-zh) · [Home](Home) · [Architecture](Architecture) · [Contributing](Contributing)

The released runtime baseline is **v1.0.3**. Track changes below against the repository's versioned issue, handoff, and risk records. A passing PR is not a merged or published fix.

## Recall work

| Problem or plan | State | Scope and acceptance | Next step |
|---|---|---|---|
| Ordinary conversation enters automatic context through raw fallback | [PR #41](https://github.com/TencentCloud/octop-memory/pull/41), open against develop | Proposed automatic injection gathers canonical Atom facts only, including optional vector Atom hits. No Atom match returns empty. Raw, page, and host-file results remain available through explicit search. No new model call or historical deletion. | Review and merge; release and consumer adoption are separate steps. |
| Existing atoms can be unrelated to the current task | Planned; not implemented in PR #41 | Add relevance admission before ranking. Entity/time overlap alone should not qualify; preserve helpful stable preferences and project constraints, and permit empty recall. | Evaluate deterministic rules and optional batched model screening, including latency and cost. |
| Truth confidence and long-term value are coupled | Planned; not implemented in PR #41 | Judge durable value before confidence/importance. Keep reusable preferences, constraints, decisions, tasks, and lessons; ordinary conversational detail can remain raw evidence. Review prompts that encourage increasing importance to preserve a candidate. | Assess reuse of the existing extraction call before adding model work. |
| Evaluation lacks representative negative queries | Planned; not implemented in PR #41 | Add casual acknowledgements and unrelated same-entity/time examples; measure unwanted injection while retaining useful fact recall. | Extend synthetic positive/negative evaluation. |

The Atom-only restriction does not classify the relevance or value of atoms already stored. Those follow-up plans remain open.

## Validation and host boundaries

PR #41 records a passing local format/lint/strict-mypy/full-test gate, including real PostgreSQL 16; targeted SQLite/PostgreSQL source-isolation checks; real Harness source integration; and OpenClaw plugin tests/type checking/build. See its [test plan](https://github.com/TencentCloud/octop-memory/pull/41) and [HANDOFF](https://github.com/TencentCloud/octop-memory/blob/fix/atom-only-auto-recall/docs/agent/HANDOFF.md#atom-only-automatic-recall) for exact results and skipped environments.

Real Hermes installation E2E and live OpenClaw hooks remain separate acceptance work. Hermes currently captures raw without automatically extracting/promoting it; with the proposed policy its prefetch remains empty until canonical atoms exist. Real Chroma/Qdrant validation is also still missing.

## Documentation state and maintenance

[PR #40](https://github.com/TencentCloud/octop-memory/pull/40) merged into **develop**. Its English engineering documents and bilingual integration guides are available there; this does not change the v1.0.3 runtime baseline.

Update the corresponding Wiki pages in the same work session whenever `docs/` changes issue descriptions, status, known risks, or development plans. Keep English/Chinese pages aligned, cite the source Issue/PR/revision, and distinguish proposed, merged, and released behavior. PR titles use English by default.

Sources: [develop project map](https://github.com/TencentCloud/octop-memory/blob/develop/docs/agent/PROJECT_MAP.md), [risk register](https://github.com/TencentCloud/octop-memory/blob/fix/atom-only-auto-recall/docs/agent/KNOWN_RISKS.md), [HANDOFF](https://github.com/TencentCloud/octop-memory/blob/fix/atom-only-auto-recall/docs/agent/HANDOFF.md), and [PR #41](https://github.com/TencentCloud/octop-memory/pull/41). Repository documents remain the source of truth; the Wiki does not schedule or implement the listed plans.
