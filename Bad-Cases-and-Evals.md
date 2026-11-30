# Bad cases & evals (Octop Memory Officers)

[中文](Bad-Cases-and-Evals-zh) · [Home](Home) · [Contributing](Contributing) · [FAQ](FAQ)

Long-term memory quality lives or dies on edge cases: paraphrased questions that return empty, noisy memories injected into unrelated tasks, superseded decisions that resurface, or extracted facts that drop important qualifiers (such as `"only for v2 APIs"`).

The **Octop Memory Officers (记忆官)** program turns real-world failure cases into permanent regression tests in `evals/`.

---

## 1. Where to submit

- **Reproducible quality bug** (missed recall, noisy injection, stale conflict, wrong extraction): open a **[Bad Case Report](https://github.com/TencentCloud/octop-memory/issues/new?template=bad_case_report.yml)** (auto-labeled `bad-case`).
- **Uncertain / tuning discussion**: start a thread in **[GitHub Discussions (#80)](https://github.com/TencentCloud/octop-memory/discussions/80)** or **Q&A** first — maintainers can convert confirmed cases into issues with one click.

## 2. How to sanitize a bad case

Never paste real personal data, company names, credentials, or internal URLs. Replace them with synthetic placeholders while preserving the **linguistic structure** that triggered the bug:

```text
Turn 1 (User): "Project Alpha v2 APIs must return JSON; keep v1 XML unchanged."
Turn 2 (User, 3 days later): "What format should v1 APIs return?"

Expected: Recall that v1 stays XML (while v2 uses JSON).
Actual: Returned empty / recalled only the v2 JSON rule.
```

## 3. Turning a bad case into an `evals/` regression PR (optional)

Want to go one step further and contribute the regression test directly?

1. Inspect existing synthetic suites under:
   - `evals/recall/` (e.g., `entity_cases.py`, lexical / negative / interrogative cases)
   - `evals/routing/` (recall routing and admission cases)
2. Add a minimal synthetic fixture reproducing the failure (or asserting expected behavior alongside a fix) using a temporary SQLite database.
3. Run the focused check and local gate:
   ```bash
   uv run pytest tests/ -k "recall or eval" -q
   make all
   ```
4. Open a PR against `develop` referencing the `bad-case` issue (`Fixes #...`).

## 4. Attribution & recognition

When your sanitized case is adopted into `evals/` or `tests/` (labeled `eval-adopted`):
- Credited inline in [`CHANGELOG.md`](https://github.com/TencentCloud/octop-memory/blob/main/CHANGELOG.md) when fixed or shipped;
- Listed permanently in [`ACKNOWLEDGMENTS.md`](https://github.com/TencentCloud/octop-memory/blob/main/ACKNOWLEDGMENTS.md) under **Bad Case Contributors & Octop Memory Officers**;
- If submitted as a PR (or adopted via `Co-authored-by`), you also appear in the repository's GitHub Contributors graph!
