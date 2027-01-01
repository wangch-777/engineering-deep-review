<div align="center">

# Engineering Deep Review Skill
**从修补症状，到解决真正的工程问题。**

A practical, evidence-driven skill for AI-assisted engineering decisions.

[中文](#中文) · [English](#english) · [Skill](SKILL.md) · [MIT License](LICENSE)

</div>

## 中文

Engineering Deep Review 是一个面向 Codex 等支持 `SKILL.md` 的 AI 编程助手的技能包。它把十条常用的深度工程分析提示词整理成可复用的任务流程，让 AI 不只给出代码，还能理解真实需求、核对证据、评估方案，并通过测试检查改动。

### 它适合做什么？

| 工作流 | 价值 |
| --- | --- |
| 根因诊断 | 区分症状和真正的故障机制，先复现再修复 |
| 需求重构与三方案比较 | 对齐用户目标、评估成本和风险，不为凑数制造方案 |
| 二阶/三阶影响、跨领域借鉴与反方检验 | 检查模块、用户行为、维护成本和边界条件，尝试证伪推荐方案 |
| Git/PR 历史与架构演进 | 找出设计意图、兼容约束和可以安全清理的遗留代码 |
| 接手成本与性能分析 | 从陌生工程师视角找认知障碍；区分慢 PR 与运行性能回归 |
| Bug/回滚/返工复盘 | 找到重复失败的共同机制，沉淀测试、项目规则、自动化或 Skill |

它是一个**按需选用**的 Skill，不要求每个小改动都执行冗长审计。工具执行、代码变更、对外共享等仍然遵循实际授权和项目约束。

### 使用方法

把本仓库（包含 `SKILL.md`、`references/` 和 `agents/`）导入你的编程助手的技能目录。例如在支持本地 skill 目录的 Codex 环境，可以将仓库克隆到：

```bash
git clone https://github.com/wangch-777/engineering-deep-review.git "${CODEX_HOME:-$HOME/.codex}/skills/engineering-deep-review"
```

Windows PowerShell（在未自定义 Codex Home 的情况下）：

```powershell
git clone https://github.com/wangch-777/engineering-deep-review.git "$HOME\.codex\skills\engineering-deep-review"
```

之后在项目里提出问题：

```text
使用 $engineering-deep-review，分析这个 Bug 的根本原因，
给出最小修复和可复现回归测试。

使用 $engineering-deep-review，分析最近 30 天的 PR，
区分交付慢与产品运行慢，给出有证据的改进方案。
```

### 新增：证据验收与可重复评测

- [证据、验收与预算](references/evidence-and-budget.md)：快速 / 聚焦 / 深度三档审查、证据账本、测试状态与停止规则。
- [评测集](evals/README.md)：8个行为场景、20个双语触发样例，含预期结果、可检查断言与 A/B 操作流程；案例和标签已提供，**尚无独立模型 A/B 或真实触发准确率结果**。

### 文件结构

```text
engineering-deep-review/
├── SKILL.md
├── agents/openai.yaml
├── references/
│   ├── decision-and-causality.md
│   ├── history-and-maintainability.md
│   ├── performance-and-retrospective.md
│   └── evidence-and-budget.md
├── evals/
│   ├── evals.json
│   ├── trigger-evals.json
│   └── README.md
├── README.md
└── LICENSE
```

设计原则：**事实优先、按需深入、最小必要变更、可回退、用实际测试验证。** 它不会自动获得额外工具权限，也不能代替人工代码审查。

---

## English

Engineering Deep Review is a reusable skill for Codex and other AI coding assistants that support the `SKILL.md` format. It turns ten engineering prompts into focused workflows for diagnosing defects, reframing requirements, comparing alternatives, and improving software using evidence.

- **First-principles debugging:** reproduce the failure, identify violated invariants, disprove competing hypotheses, and verify a minimal fix.
- **Decision quality:** clarify material preferences, compare three meaningful approaches when useful, examine second- and third-order impacts, and challenge the preferred solution.
- **Architecture archaeology:** investigate relevant Git history and PRs to distinguish deliberate designs, compatibility constraints, and obsolete workarounds.
- **Maintainability and performance:** consider the cost of onboarding a new engineer; distinguish delivery-cycle delays, CI bottlenecks, and runtime performance regressions.
- **Retrospectives:** find recurring failure mechanisms and propose the lowest-cost prevention, such as regression tests, checks, project rules, or a focused skill.

Install the repository as a skill in your compatible coding environment, then invoke `$engineering-deep-review` for the specific analysis you need. See the Chinese quick start above for example clone commands.

The skill is documentation-driven and does not run any external service by itself. It avoids forcing a full audit on every small change and does not grant permission to modify repositories, production data, or global settings.

### Evidence, budget and evaluations

Choose a quick, focused or deep review based on risk, evidence and the user's budget. The [evidence and acceptance guide](references/evidence-and-budget.md) provides traceable findings, test statuses and stop criteria. The [evaluation suite](evals/README.md) provides eight behavioral tests and twenty balanced bilingual trigger queries for reproducible comparisons; independent model A/B or live activation results are not yet reported.

## License

MIT. Contributions that improve evidence quality, verification, and practical engineering workflows are welcome.
