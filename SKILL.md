---
name: engineering-deep-review
description: 对复杂软件缺陷、架构设计、产品取舍、性能问题、Git/PR 历史或重复返工做证据驱动的深度审查与修复。适用于用户要求第一性原理、三方案对比、反方论证、二三阶影响、架构溯源、接手成本、慢 PR 分析或事故复盘；不把简单明确的小改动强制升级为完整审计。 Evidence-driven deep review and repair of complex software defects, architecture decisions, product trade-offs, performance issues, Git/PR history, and recurring rework. Use for first-principles root cause analysis, three meaningful alternatives, counterarguments, second- and third-order effects, architecture archaeology, developer onboarding cost, slow PR analysis, or incident retrospectives. Skip full audits for simple, well-defined changes.
---

# 工程深度审查与决策

目标：找到真正值得解决的问题，以证据而非直觉评估替代方案，把重复成本转化为可验证的工程改进。按本次任务选择模式，不机械执行全部十项。

## 先确定任务和边界

- 先读取用户明确的目标、现有项目约束、当前分支和相关实现；区分 **用户的目标、观察到的症状、推测的原因、指定的手段**。若问题定义可能错，指出具体证据与更合适的问题，不擅自改变最终目标。
- 区分确定事实、推断、待验证假设。优先自行调查能查到的信息；仅对会实质影响方案的未知偏好、预算、风险、兼容性、上线时机发问。用户要求对齐喜好时，先询问必要问题，再给有真实差异的三版方案。
- 诊断/建议任务保持只读；明确授权修复时，保持原有行为与项目工作流，做最小必要修改，验证后再报告。不随意改配置、重写历史、向远端推送、删除数据或新增站外行动。
- 简单问题可直接复现、修复、测试；只在深度分析有价值或用户要求时使用下面的扩展模式。

## 审查深度与预算

- 先根据任务风险、可逆性、用户指定范围和可用证据选择快速、聚焦或深度审查；用户提供的时间、成本和工具预算优先。小改动不扩展为全仓审查。复杂任务先给一个有边界的证据计划，再按价值逐步扩展。
- 每轮调查后检查是否已经能作出稳健决定；缺失关键权限/数据、已达预算或继续探索的预期收益不足时，交付当前结论、未知项与下一步。不可见的 token、费用或额度不要估作实测值。详见 [证据、验收与预算](references/evidence-and-budget.md)。

## 选择模式

| 请求 | 使用方式 |
|---|---|
| 第一性原理、修 Bug、追根溯源 | 复现 → 不变量/因果链 → 证伪 → 最小修复 → 回归。见 [分析与验证](references/decision-and-causality.md) |
| 需求定义、设计取舍、给三版方案 | 目标与偏好 → 三个真正不同的选项 → 影响与反方检验 → 推荐，必要时等用户选。见 [分析与验证](references/decision-and-causality.md) |
| Git 历史、架构演变、历史包袱、接手成本 | 依据提交、PR、测试、调用关系重建设计理由，区分遗留与业务不变量。见 [历史与可维护性](references/history-and-maintainability.md) |
| 最近 N 天慢 PR、卡顿、性能 | 先区分 PR 交付周期慢、CI 慢、产品运行慢，再取数据及复现证据。见 [性能与复盘](references/performance-and-retrospective.md) |
| Bug、回滚、返工、重复修改复盘 | 聚类失败机制，优先能阻止复发的测试/流程/规则或 Skill，衡量收益。见 [性能与复盘](references/performance-and-retrospective.md) |

## 交付

- 记录关键结论与可追溯证据，明确事实、推断和假设；执行修复时逐项报告实际观察的测试结果，区分通过、失败、未运行、环境阻塞。不得用代码审阅代替运行测试，也不得用抽样冒充全量。这些记录可简化为几行，不要求机械输出所有模板。
按实际任务输出：结论（含置信度）、核心证据（文件/行号/提交/PR/测量）、根因与未确认事项、推荐与替代方案、影响/风险、实施与验收。不需要的段落可省略；响应不必冗长。

若执行修复，报告变更和实际运行过的测试或基准、失败/未运行内容及其原因；别把计划当完成。对重大方案至少提出一个可推翻推荐的观察条件及安全回退办法。只有项目存在相应需求并获授权才写入项目规则、自动化或 Skill；从真实共性缺陷出发，不沉淀过度宽泛的规则。
