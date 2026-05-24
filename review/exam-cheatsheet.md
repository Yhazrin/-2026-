---
title: "Exam Cheat Sheet / 考试速查表"
type: reference
tags: [exam, cheat-sheet, quick-reference]
---

# Exam Cheat Sheet / 考试速查表 ★★★

## Quick Decision Guide / 快速决策指南

### "Which process group?" / "哪个过程组？"
| If the question mentions... | It's... |
|---------------------------|---------|
| Authorizing, charter, initiating | **Initiating** (启动) |
| Planning, estimating, defining, creating plan | **Planning** (规划) |
| Performing, executing, producing deliverables | **Executing** (执行) |
| Monitoring, controlling, comparing, variance | **M&C** (监控) |
| Closing, lessons learned, final product | **Closing** (收尾) |

### "Which knowledge area?" / "哪个知识领域？"
| If the question mentions... | It's... |
|---------------------------|---------|
| Charter, plan, change control, EVM | **Integration** (整合) |
| WBS, requirements, scope, validation | **Scope** (范围) |
| Schedule, critical path, duration, PERT | **Time** (时间) |
| Budget, cost, EVM indices | **Cost** (成本) |
| Quality, defects, testing, QA/QC | **Quality** (质量) |
| Team, motivation, conflict, training | **HR** (人力资源) |
| Risk, threat, opportunity, EMV | **Risk** (风险) |
| Contract, procurement, vendor, buy | **Procurement** (采购) |
| Stakeholder, communication, engagement | **Stakeholder** (干系人) |

## Top 20 Must-Know Facts / 20个必知要点

### Chapter 1: Overview / 概述
1. **Triple Constraint**: Scope, Time, Cost (Quality at center)
2. **PMO types**: Supportive (low control), Controlling (moderate), Directive (high)
3. **Organization structures**: Functional → Weak Matrix → Balanced → Strong → Projectized
4. **Project selection**: NPV (higher=better), IRR (higher=better), Payback (shorter=better)

### Chapter 2: Integration / 整合
5. **PM assigned BEFORE charter** is developed
6. **All changes go through change control** — no exceptions
7. **CCB** approves/rejects changes — not the PM alone
8. **EVM**: CPI = EV/AC (cost), SPI = EV/PV (schedule)

### Chapter 3: Scope / 范围
9. **100% Rule**: WBS includes ALL project work
10. **Scope Creep** = uncontrolled expansion; **Gold Plating** = adding extras
11. **Validate Scope** is done AFTER Quality Control, by customer/sponsor

### Chapter 4: Time / 时间
12. **Critical Path** = longest path = shortest project duration = zero float
13. **PERT**: tE = (tO + 4tM + tP) / 6
14. **Crashing** = add resources (cost↑); **Fast Tracking** = parallel (risk↑)
15. **Lead** = successor starts early; **Lag** = delay between activities

### Chapter 5: Cost / 成本
16. **Cost Baseline** includes contingency reserves; **Project Budget** adds management reserves
17. **EAC = BAC/CPI** (most common formula)
18. **Prevention is cheaper than detection**; Internal failure cheaper than external

### Chapter 6: Quality / 质量
19. **QA** = process-oriented (prevent); **QC** = product-oriented (detect)
20. **Pareto** = 80/20 rule; **Control Chart** = process stability

## EVM Quick Reference / EVM速查

### The "EV First" Rule / "EV在前"规则
```
All variances: EV - Other
All indices:   EV / Other
Cost:          Use AC
Schedule:      Use PV
```

### Interpretation Table / 解读表
| Metric | Good | Bad | Meaning |
|--------|------|-----|---------|
| CV > 0 | ✓ | | Under budget |
| CV < 0 | | ✗ | Over budget |
| SV > 0 | ✓ | | Ahead of schedule |
| SV < 0 | | ✗ | Behind schedule |
| CPI > 1 | ✓ | | Cost efficient |
| CPI < 1 | | ✗ | Cost inefficient |
| SPI > 1 | ✓ | | Schedule efficient |
| SPI < 1 | | ✗ | Schedule inefficient |

### EAC Formulas / EAC公式
| Situation | Formula |
|-----------|---------|
| Typical variance (most common) | EAC = BAC / CPI |
| Atypical variance (one-time) | EAC = AC + (BAC - EV) |
| Both CPI and SPI matter | EAC = AC + (BAC-EV)/(CPI×SPI) |

## Contract Quick Reference / 合同速查

### Risk Distribution / 风险分配
```
FFP (固定总价)         → Seller bears risk (卖方风险)
FPIF (固定总价+激励)    → Shared, seller more
T&M (工料合同)          → Shared
CPIF (成本+激励费)      → Shared, buyer more
CPFF (成本+固定费)       → Buyer bears risk (买方风险)
CPAF (成本+奖励费)       → Buyer bears most risk
```

### Contract Type Memory Aid / 合同类型记忆
| Contract | Who has risk? | Price certainty |
|----------|--------------|-----------------|
| **FFP** | Seller | High |
| **T&M** | Shared | Medium |
| **Cost Plus** | Buyer | Low |

## Conflict Resolution Quick Reference / 冲突解决速查

| Style | Win-Lose? | Best for |
|-------|-----------|----------|
| **Collaborate** | Win-Win | Best outcome, have time |
| **Compromise** | Lose-Lose | Need partial satisfaction |
| **Smooth** | Win-Lose | Maintain relationships |
| **Force** | Win-Lose | Emergency |
| **Withdraw** | Lose-Lose | Cooling off |

**Most effective: Collaborate** (合作/解决问题)
**Least effective: Withdraw** (撤退/回避)

## Motivation Theory Quick Reference / 激励理论速查

| Theory | Key Point |
|--------|-----------|
| **Maslow** | 5 levels: Physiological → Safety → Social → Esteem → Self-Actualization |
| **Herzberg** | Hygiene (prevent dissatisfaction) vs Motivators (actually motivate) |
| **McGregor X** | Workers are lazy → Authoritarian management |
| **McGregor Y** | Workers want to work → Participative management |
| **McClelland** | Achievement, Affiliation, Power |
| **Expectancy (Vroom)** | Motivation = Expectancy × Instrumentality × Valence |

## Risk Response Quick Reference / 风险应对速查

### For Threats (Negative Risks) / 威胁应对
| Strategy | What it does |
|----------|-------------|
| **Avoid** | Eliminate the threat |
| **Transfer** | Shift to third party (insurance, contracts) |
| **Mitigate** | Reduce probability or impact |
| **Accept** | Acknowledge (active: contingency plan; passive: do nothing) |

### For Opportunities (Positive Risks) / 机会应对
| Strategy | What it does |
|----------|-------------|
| **Exploit** | Ensure it happens |
| **Share** | Assign to capable third party |
| **Enhance** | Increase probability or impact |
| **Accept** | Take advantage if it occurs |

## Quality Tools Quick Reference / 质量工具速查

| Tool | Use |
|------|-----|
| **Cause-and-Effect (Fishbone)** | Root cause analysis |
| **Flowchart** | Process steps |
| **Check Sheet** | Data collection |
| **Pareto** | 80/20 rule, prioritize |
| **Histogram** | Distribution |
| **Control Chart** | Process stability |
| **Scatter Diagram** | Variable relationships |

## PERT Quick Reference / PERT速查

| Formula | When to use |
|---------|-------------|
| tE = (tO + 4tM + tP) / 6 | Beta distribution (standard) |
| tE = (tO + tM + tP) / 3 | Triangular distribution |
| σ = (tP - tO) / 6 | Standard deviation |
| σ² = [(tP - tO) / 6]² | Variance |

**Probability ranges:**
- 1σ = 68.26%
- 2σ = 95.46%
- 3σ = 99.73%

## Stakeholder Grid / 干系人网格

```
         High Power
              │
   Keep       │    Manage
   Satisfied  │    Closely
              │
──────────────┼──────────────
              │
   Monitor    │    Keep
   (Minimal)  │    Informed
              │
         Low Power
    Low Interest    High Interest
```

## Communication Channels / 沟通渠道

**Formula: n(n-1)/2**

| People | Channels |
|--------|----------|
| 5 | 10 |
| 10 | 45 |
| 15 | 105 |
| 20 | 190 |

## Tuckman's Team Development / 塔克曼团队发展

```
Forming → Storming → Norming → Performing → Adjourning
 形成      震荡       规范       执行         解散
```

## Key Distinctions / 关键区别

| Concept A | Concept B | Difference |
|-----------|-----------|------------|
| **Quality** | **Grade** | Low quality always bad; low grade OK |
| **Precision** | **Accuracy** | Precision = repeatability; Accuracy = closeness to true |
| **QA** | **QC** | QA = process (prevent); QC = product (detect) |
| **Scope Validation** | **Quality Control** | Validation = acceptance; QC = correctness |
| **Crashing** | **Fast Tracking** | Crashing = add resources; Fast Track = parallel |
| **Cost Baseline** | **Project Budget** | Budget = Baseline + Management Reserve |
| **Contingency** | **Management Reserve** | Contingency = known risks; Management = unknown |
| **Product Scope** | **Project Scope** | Product = features; Project = work to deliver |
| **Program** | **Portfolio** | Program = related projects; Portfolio = strategic mix |
| **FFP** | **Cost Plus** | FFP = seller risk; Cost Plus = buyer risk |

---

*Quick reference for exam preparation / 考试准备速查*
*Covering all 10 chapters of Software Project Management / 涵盖软件项目管理全部10章*
