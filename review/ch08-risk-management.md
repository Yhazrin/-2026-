---
chapter: 8
title: "Risk Management / 项目风险管理"
source: "Chapter8-RiskManagement.pdf"
pages: 58
tags: [risk, qualitative, quantitative, risk-register, EMV, decision-tree, Monte-Carlo, response-strategies, risk-audit]
---

# Chapter 8: Risk Management / 项目风险管理

## 8.1 Overview / 概述

**Definition / 定义:**
- Includes the processes of conducting **risk management planning, identification, analysis, response planning, response implementation, and monitoring** risk on a project.
- 包括**风险管理规划、识别、分析、应对规划、应对实施和监控**的过程。

**Risk Definition / 风险定义:**
- An **uncertain event or condition** that, if it occurs, has a **positive or negative effect** on project objectives.
- 一个**不确定的事件或条件**，如果发生，会对项目目标产生**正面或负面影响**。

**Key Concept / 关键概念:**
- **Threat** (威胁): Negative risk — may harm the project
- **Opportunity** (机会): Positive risk — may benefit the project
- **Known Risks** (已知风险): Identified and analyzed
- **Unknown Risks** (未知风险): Cannot be identified; use management reserves
- **Residual Risks** (残余风险): Risks remaining after responses
- **Secondary Risks** (次生风险): New risks caused by risk responses

**Processes (7 total) / 七个过程:**
1. **Plan Risk Management** (规划风险管理) — Planning
2. **Identify Risks** (识别风险) — Planning
3. **Perform Qualitative Risk Analysis** (实施定性风险分析) — Planning
4. **Perform Quantitative Risk Analysis** (实施定量风险分析) — Planning
5. **Plan Risk Responses** (规划风险应对) — Planning
6. **Implement Risk Responses** (实施风险应对) — Executing
7. **Monitor Risks** (监控风险) — M&C

## 8.2 Plan Risk Management / 规划风险管理

**Purpose / 目的:**
- Define how to conduct risk management activities (定义如何开展风险管理活动)

**Key Outputs / 关键输出:**
- **Risk Management Plan** (风险管理计划): Includes methodology, roles, budget, timing, risk categories, definitions, probability/impact matrix, stakeholder tolerances

**Risk Categories / 风险类别 (RBS - Risk Breakdown Structure):**
```
Project Risks
├── Technical (技术)
│   ├── Requirements
│   ├── Technology
│   ├── Complexity
│   └── Performance
├── External (外部)
│   ├── Suppliers
│   ├── Regulatory
│   ├── Market
│   └── Customer
├── Organizational (组织)
│   ├── Resources
│   ├── Funding
│   ├── Priorities
│   └── Dependencies
└── Project Management (项目管理)
    ├── Estimating
    ├── Planning
    ├── Controlling
    └── Communication
```

## 8.3 Identify Risks / 识别风险

**Purpose / 目的:**
- Identify individual risks and sources of risk (识别个别风险和风险来源)
- Document risk characteristics (记录风险特征)

**Tools & Techniques / 工具与技术:**
1. **Expert Judgment** (专家判断)
2. **Brainstorming** (头脑风暴)
3. **Delphi Technique** (德尔菲技术): Anonymous expert consensus
4. **Interviewing** (访谈)
5. **Root Cause Analysis** (根本原因分析)
6. **Checklists** (检查单): Based on historical data
7. **SWOT Analysis** (SWOT分析): Strengths, Weaknesses, Opportunities, Threats
8. **Assumption and Constraint Analysis** (假设和制约因素分析)
9. **Document Analysis** (文件分析)
10. **Prompt Lists** (提示清单): TECOP (Technical, Environmental, Commercial, Operational, Political)

**Key Outputs / 关键输出:**
- **Risk Register** (风险登记册)
- **Risk Report** (风险报告)

## 8.4 Perform Qualitative Risk Analysis / 实施定性风险分析

**Purpose / 目的:**
- Prioritize risks by probability and impact (按概率和影响优先排序)
- Determine risk urgency (确定风险紧迫性)
- **Subjective** assessment (主观评估)

**Probability and Impact Matrix / 概率影响矩阵 ★★★**

| Probability | Very Low (0.05) | Low (0.10) | Moderate (0.20) | High (0.40) | Very High (0.80) |
|-------------|----------------|------------|-----------------|-------------|-----------------|
| **Very High** | 0.05 | 0.10 | 0.20 | 0.40 | **0.80** |
| **High** | 0.03 | 0.06 | 0.12 | 0.24 | 0.48 |
| **Moderate** | 0.02 | 0.04 | 0.08 | 0.16 | 0.32 |
| **Low** | 0.01 | 0.02 | 0.04 | 0.08 | 0.16 |
| **Very Low** | 0.005 | 0.01 | 0.02 | 0.04 | 0.08 |

**Risk Score = Probability × Impact** (风险值 = 概率 × 影响)

**Risk Rating / 风险评级:**
- **Red (High)** (红色/高): Score > 0.20 → Immediate action required
- **Yellow (Medium)** (黄色/中): Score 0.10-0.20 → Plan response
- **Green (Low)** (绿色/低): Score < 0.10 → Monitor

**Risk Urgency / 风险紧迫性:**
- Proximity (临近性): How soon might the risk occur?
- Time to implement response (应对实施时间)
- Controllability (可控性)

## 8.5 Perform Quantitative Risk Analysis / 实施定量风险分析

**Purpose / 目的:**
- Numerically analyze effect of identified risks (数值分析已识别风险的影响)
- **Objective** assessment (客观评估)

**Tools & Techniques / 工具与技术:**

### Expected Monetary Value (EMV) / 预期货币价值 ★★★

**Formula / 公式:**
```
EMV = Probability × Impact
```

**Decision Tree Example / 决策树示例:**
```
Decision: Launch Product A or Product B?

Product A:
├── Success (60%): +$500,000
│   EMV = 0.60 × 500,000 = $300,000
└── Failure (40%): -$200,000
    EMV = 0.40 × (-200,000) = -$80,000

Total EMV(A) = 300,000 + (-80,000) = $220,000

Product B:
├── Success (80%): +$300,000
│   EMV = 0.80 × 300,000 = $240,000
└── Failure (20%): -$100,000
    EMV = 0.20 × (-100,000) = -$20,000

Total EMV(B) = 240,000 + (-20,000) = $220,000
```

**Decision:** Both have same EMV, but Product B has lower risk (smaller loss potential).

### Decision Tree with Insurance / 含保险的决策树

```
Option 1: No Insurance
├── No disaster (90%): $0
│   EMV = 0.90 × 0 = $0
└── Disaster (10%): -$500,000
    EMV = 0.10 × (-500,000) = -$50,000

Total EMV(No Insurance) = -$50,000

Option 2: Buy Insurance ($10,000/year)
├── No disaster (90%): -$10,000
│   EMV = 0.90 × (-10,000) = -$9,000
└── Disaster (10%): -$10,000 + $500,000 insurance = $490,000
    EMV = 0.10 × 490,000 = $49,000

Total EMV(Insurance) = -9,000 + 49,000 = $40,000

Net benefit of insurance = $40,000 - (-$50,000) = $90,000
```

### Monte Carlo Simulation / 蒙特卡洛模拟

**Definition / 定义:**
- Uses random sampling and statistical modeling (使用随机抽样和统计建模)
- Runs thousands of simulations (运行数千次模拟)
- Produces probability distribution of outcomes (产出结果的概率分布)

**Application / 应用:**
- Schedule risk analysis (进度风险分析)
- Cost risk analysis (成本风险分析)
- Range of possible project completion dates/costs

**Output / 输出:**
- Probability of meeting schedule/budget
- Confidence levels (置信水平)
- S-curve showing cumulative probability

### Sensitivity Analysis / 敏感性分析
- Determines which risks have greatest impact (确定哪些风险影响最大)
- **Tornado diagram** (龙卷风图): Shows relative impact of each variable

### Three-Point Estimating / 三点估算
- Same PERT formula: tE = (tO + 4tM + tP) / 6
- Applied to cost estimates for risk analysis

## 8.6 Plan Risk Responses / 规划风险应对 ★★★

### Strategies for Negative Risks (Threats) / 负面风险应对策略

| Strategy | Description | When to Use |
|----------|-------------|-------------|
| **Avoid** (规避) | Eliminate the threat (消除威胁) | Can change plan to avoid risk entirely |
| **Transfer** (转移) | Shift impact to third party (转移给第三方) | Insurance, warranties, contracts |
| **Mitigate** (减轻) | Reduce probability or impact (降低概率或影响) | Can reduce to acceptable level |
| **Accept** (接受) | Acknowledge, don't act (承认但不采取行动) | Cannot or choose not to address |

**Accept Types / 接受类型:**
- **Active Acceptance** (主动接受): Develop contingency plan (制定应急计划)
- **Passive Acceptance** (被动接受): Accept consequences if occur (接受后果)

### Strategies for Positive Risks (Opportunities) / 正面风险应对策略

| Strategy | Description |
|----------|-------------|
| **Exploit** (开拓) | Ensure opportunity is realized (确保机会实现) |
| **Share** (分享) | Assign to third party best able to capture (分配给最能获取的第三方) |
| **Enhance** (提高) | Increase probability or impact (提高概率或影响) |
| **Accept** (接受) | Take advantage if it occurs (如果发生就利用) |

### Strategies for Both / 通用策略
- **Escalate** (上报): Risk is outside project scope (风险超出项目范围)

### Response Examples / 应对示例

| Risk | Strategy | Response |
|------|----------|----------|
| Key developer quits | Mitigate | Cross-train team members |
| Server failure | Transfer | Purchase support contract |
| Regulatory change | Avoid | Change scope to avoid requirement |
| Market opportunity | Exploit | Allocate best resources |
| Technology adoption | Share | Partner with experienced vendor |
| Unknown risks | Accept | Set management reserves |

## 8.7 Implement Risk Responses / 实施风险应对

**Purpose / 目的:**
- Ensure agreed-upon risk responses are carried out (确保商定的风险应对被执行)

**Key Activities / 关键活动:**
- Execute risk response plans (执行风险应对计划)
- Track identified risks (跟踪已识别风险)
- Monitor residual risks (监控残余风险)
- Identify new risks (识别新风险)

## 8.8 Monitor Risks / 监控风险

**Purpose / 目的:**
- Monitor identified risks (监控已识别风险)
- Identify new risks (识别新风险)
- Evaluate risk process effectiveness (评估风险过程有效性)

**Tools & Techniques / 工具与技术:**
- **Audits** (审计): Examine effectiveness of risk responses
- **Variance and Trend Analysis** (偏差和趋势分析)
- **Technical Performance Measurement** (技术绩效测量)
- **Reserve Analysis** (储备分析): Compare reserve to remaining risk

**Key Outputs / 关键输出:**
- Work Performance Information (工作绩效信息)
- Change Requests (变更请求)
- Project Management Plan Updates (项目管理计划更新)
- Risk Register Updates (风险登记册更新)

## 8.9 Risk Register / 风险登记册

**Contents / 内容:**
| Field | Description |
|-------|-------------|
| Risk ID | Unique identifier |
| Risk Description | What might happen |
| Risk Category | Technical, External, Organizational, PM |
| Probability | Likelihood of occurrence |
| Impact | Effect on objectives |
| Risk Score | Probability × Impact |
| Priority | High, Medium, Low |
| Response Strategy | Avoid, Transfer, Mitigate, Accept |
| Response Plan | Specific actions |
| Owner | Person responsible |
| Status | Open, Closed, Triggered |
| Triggers | Warning signs |

## 8.10 Risk Response Examples from Slides / 课件风险应对示例

### Example 1: Construction Project

| Risk | P | I | Score | Strategy | Response |
|------|---|---|-------|----------|----------|
| Weather delays | 0.3 | 0.6 | 0.18 | Mitigate | Schedule buffer, indoor alternatives |
| Material shortage | 0.2 | 0.7 | 0.14 | Transfer | Fixed-price contracts with suppliers |
| Permit delays | 0.1 | 0.8 | 0.08 | Avoid | Submit applications early |
| Safety incidents | 0.1 | 0.9 | 0.09 | Mitigate | Safety training, PPE |
| Scope creep | 0.4 | 0.5 | 0.20 | Mitigate | Change control process |

### Example 2: IT Project

| Risk | P | I | Score | Strategy | Response |
|------|---|---|-------|----------|----------|
| Key staff turnover | 0.3 | 0.7 | 0.21 | Mitigate | Knowledge sharing, documentation |
| Technology failure | 0.2 | 0.8 | 0.16 | Transfer | Vendor support agreement |
| Requirements change | 0.5 | 0.6 | 0.30 | Mitigate | Agile methodology, iterations |
| Integration issues | 0.4 | 0.5 | 0.20 | Mitigate | Early integration testing |
| Data loss | 0.1 | 0.9 | 0.09 | Transfer | Backup and recovery service |

## 8.11 Key Formulas / 关键公式汇总

| Formula | Description |
|---------|-------------|
| EMV = Probability × Impact | Expected Monetary Value / 预期货币价值 |
| Risk Score = P × I | Risk priority calculation |
| Decision Tree EMV = Σ(P × Impact) | Multi-outcome decision |
| Monte Carlo | Statistical simulation |
| tE = (tO + 4tM + tP) / 6 | PERT (risk-adjusted estimates) |
| Contingency Reserve | For known risks |
| Management Reserve | For unknown risks |

## 8.12 Key Terms / 关键术语

| English | Chinese | Definition |
|---------|---------|------------|
| Risk | 风险 | Uncertain event affecting objectives |
| Threat | 威胁 | Negative risk |
| Opportunity | 机会 | Positive risk |
| Risk Register | 风险登记册 | Document of all identified risks |
| EMV | 预期货币价值 | Probability × Impact in monetary terms |
| Monte Carlo | 蒙特卡洛模拟 | Statistical simulation technique |
| Decision Tree | 决策树 | Graphical decision analysis |
| Qualitative Analysis | 定性分析 | Subjective risk prioritization |
| Quantitative Analysis | 定量分析 | Numerical risk analysis |
| Avoid | 规避 | Eliminate the threat |
| Transfer | 转移 | Shift to third party |
| Mitigate | 减轻 | Reduce probability or impact |
| Accept | 接受 | Acknowledge the risk |
| Exploit | 开拓 | Ensure opportunity realized |
| Share | 分享 | Assign to capable party |
| Enhance | 提高 | Increase probability or impact |
| Contingency Reserve | 应急储备 | For known risks |
| Management Reserve | 管理储备 | For unknown risks |
| Residual Risk | 残余风险 | Risk remaining after response |
| Secondary Risk | 次生风险 | New risk from response |
| Risk Trigger | 风险触发器 | Warning sign that risk may occur |
| Risk Audit | 风险审计 | Evaluate response effectiveness |
| Sensitivity Analysis | 敏感性分析 | Which variables matter most |
| Tornado Diagram | 龙卷风图 | Visual sensitivity analysis |
| S-Curve | S曲线 | Cumulative probability distribution |

---

*Source: Chapter8-RiskManagement.pdf (58 pages) / 来源：第8章-风险管理.pdf*
