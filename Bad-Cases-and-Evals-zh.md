# Bad Case 与评测共建（「Octop 记忆官」）

[English](Bad-Cases-and-Evals) · [首页](Home) · [共建与验证](Contributing-zh) · [常见问题](FAQ-zh)

Agent 长期记忆的好坏，几乎全由真实边界案例决定：换个问法就搜不到、无关任务被塞进噪音记忆、决策更新后旧结论阴魂不散、或者提炼时弄丢了关键限定条件（比如漏掉「仅限 v2 新接口」）。

**「Octop 记忆官」** 共建计划的目标，就是把大家在真实场景里踩到的记忆翻车案例，持续沉淀成仓库里的 `evals/` 回归测试集，让每个修过的坑永远不再退化。

---

## 1. 该发到哪里？

- **可复现的记忆质量问题**（存了搜不到、误注入噪音、冲突未更新、提炼偏差）：直接使用 **[Bad Case Report 表单](https://github.com/TencentCloud/octop-memory/issues/new?template=bad_case_report.yml)** 提交（自动带 `bad-case` 标签）。
- **还不确定是 Bug 还是参数/提示词调优**：欢迎先在 **[记忆官招募帖 (#80)](https://github.com/TencentCloud/octop-memory/discussions/80)** 或 **Q&A** 讨论，确认后维护者可一键转为跟踪 Issue。

## 2. 如何安全脱敏一个 Bad Case？

切勿粘贴真实姓名、公司/项目名、密钥或内网地址。用占位符替换实体名，但**保留触发问题的句式结构与冲突关系**：

```text
第 1 轮（用户）：「项目 Alpha 的 v2 新接口统一返回 JSON，v1 旧接口保持 XML 不变。」
第 2 轮（3 天后）：「v1 接口应该返回什么格式？」

期望结果：召回“v1 保持 XML（v2 用 JSON）”。
实际表现：召回为空 / 只召回了 v2 返回 JSON 的规则。
```

## 3. 进阶：把 Bad Case 直接做成 `evals/` 回归 PR（可选）

如果你想顺手把案例写成自动化回归用例：

1. 参考仓库现有合成评测目录：
   - `evals/recall/`（实体召回、词法字段、问句与无答案负例）
   - `evals/routing/`（召回路由与准入策略）
2. 用合成数据和临时 SQLite 数据库写一个最小复现用例；
3. 运行聚焦测试和本地门禁：
   ```bash
   uv run pytest tests/ -k "recall or eval" -q
   make all
   ```
4. 向 `develop` 分支发起 PR，并关联对应 `bad-case` Issue（`Fixes #...`）。

## 4. 致谢与激励

你的脱敏案例被采纳进 `evals/` 或回归测试（打上 `eval-adopted` 标签）后：
- 修复或合入版本时，在 [`CHANGELOG.md`](https://github.com/TencentCloud/octop-memory/blob/main/CHANGELOG.md) 中逐条署名致谢；
- 永久收录进 [`ACKNOWLEDGMENTS.md`](https://github.com/TencentCloud/octop-memory/blob/main/ACKNOWLEDGMENTS.md) 的 **Bad Case Contributors & Octop Memory Officers（记忆官）** 名单；
- 直接提交 PR 或通过 `Co-authored-by` 采纳的案例，还会同步展示在 GitHub Contributors 贡献者墙上！
