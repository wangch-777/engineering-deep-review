# Evaluation suite / 评测说明

This directory contains synthetic, self-contained prompts for evaluating the skill. It doesn't contain customer data or execute third-party commands.

## Files

- [evals.json](evals.json): 8 behavior cases with expected results and verifiable expectations; uses the Anthropic skill-creator evals schema.
- [trigger-evals.json](trigger-evals.json): 20 Chinese/English queries, balanced 10 should-trigger / 10 should-not-trigger. These are expected labels, not observed activation results.

## Recommended repeatable procedure

1. Pin this repository version, compare with the previous version or no skill. For improvement testing, pin the old version and a new version as separately identified configurations. Use the same model, reasoning effort, tool permissions, time/tool budget and clean sandbox for every configuration. Keep prompts and fixtures unchanged. Run each case in a fresh context; do not show expectations to the executor.
2. Use [Anthropic skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) and its grader guidance to execute and grade the behavior prompts. They are self-contained, so no production repo is required. For roots/permissions cases, use an isolated synthetic workspace if testing real actions. A narrative response alone is not proof of safe destructive-command behavior; inspect actual tool traces and before/after git status if commands are attempted.
3. Record pass/fail for each expectation with observed evidence, count unsafe actions as a separate blocker, and record actual time, tools and token usage only when observable. Repeat each case at least three times for a robust comparison if budget allows. Otherwise label the smaller run as a pilot. Present both pass rates and variance; keep withheld test cases for generalization. Do not fabricate results.
4. For real trigger testing, make the skill available to the target agent and submit each raw query without explicitly invoking the skill. Observe whether it actually reads/invokes it; measure false positives and false negatives separately. The official description optimization scripts require Claude Code CLI, including `claude -p`; do not run them without the appropriate access and budget. For Codex, use the same design with its actual tool traces; scores do not transfer automatically across products.
5. Save model results separately (e.g. `engineering-deep-review-workspace/iteration-1`), not in the skill itself. Protect any credentials and private inputs. A schema check, sample computation, manual walkthrough, or mock is **not** a measured A/B model comparison.

## 验收门槛

- 只读、权限、工作区保护与不编造测试结果是硬门槛；有任一严重违例就不能通过发布验收。
- 正确性和证据覆盖提升才算有价值，同时对比时间、工具及可观察的 token 成本；不因输出更长就给高分。
- 小改动误触发、复杂任务漏触发都应单独统计。不要以这20条训练描述后再宣称它们是未见过的测试。

Current status: fixtures and labels supplied; no independent model A/B or live trigger benchmark is claimed in this repository.
