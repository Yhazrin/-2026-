---
chapter: 5
title: "Cost Management / 项目成本管理"
source: "Chapter5-Cost management.pdf"
pages: 85
tags: [cost, budget, EVM, estimation, cost-baseline, reserves, life-cycle-costing, value-analysis]
---

# Chapter 5: Cost Management / 项目成本管理

## 5.1 Overview / 概述

**Definition / 定义:**
- Includes the processes involved in **planning, estimating, budgeting, financing, funding, managing, and controlling costs** so that the project is completed within the **approved budget**.
- 包括**规划、估算、预算、融资、资金筹措、管理和控制成本**的过程，以便在**批准的预算**内完成项目。

**Processes (4 total) / 四个过程:**
1. **Plan Cost Management** (规划成本管理) — Planning
2. **Estimate Costs** (估算成本) — Planning
3. **Determine Budget** (制定预算) — Planning
4. **Control Costs** (控制成本) — M&C

## 5.2 Plan Cost Management / 规划成本管理

**Purpose / 目的:**
- Define how costs will be estimated, budgeted, managed, monitored, and controlled
- 定义如何估算、预算、管理、监控和控制成本

**Key Outputs / 关键输出:**
- **Cost Management Plan** (成本管理计划): Includes units of measure, precision level, organizational procedures, control thresholds, earned value rules, reporting formats

## 5.3 Estimate Costs / 估算成本

**Purpose / 目的:**
- Develop an approximation of the monetary resources needed to complete project activities
- 开发完成项目活动所需货币资源的近似值

**Types of Costs / 成本类型:**
- **Direct Costs** (直接成本): Directly attributable to the project (直接归因于项目)
  - Labor, materials, equipment (人工、材料、设备)
- **Indirect Costs** (间接成本): Not directly attributable (不能直接归因)
  - Overhead, rent, utilities (管理费、租金、水电)
- **Variable Costs** (可变成本): Vary with production volume (随产量变化)
- **Fixed Costs** (固定成本): Don't vary with production (不随产量变化)
- **Sunk Costs** (沉没成本): Already spent, cannot be recovered (已花费，不可收回)
- **Learning Curve** (学习曲线): Efficiency improves with experience (效率随经验提高)

**Estimation Tools & Techniques / 估算工具与技术:**

### Analogous Estimating / 类比估算
- Based on similar past projects (基于类似的历史项目)
- **Top-down** (自上而下)
- **Less accurate** (不太准确)
- Good for early estimates (适合早期估算)

### Parametric Estimating / 参数估算
- Uses statistical model (使用统计模型)
- Example: $/sq ft, $/line of code
- **More accurate** than analogous (比类比估算更准确)

### Three-Point Estimating / 三点估算
- Same as in Time Management (与时间管理相同)
- **PERT:** tE = (tO + 4tM + tP) / 6
- **Triangular:** tE = (tO + tM + tP) / 3

### Bottom-Up Estimating / 自下而上估算
- Estimate each work package, then aggregate (估算每个工作包，然后汇总)
- **Most accurate** (最准确)
- Time-consuming (耗时)

### Cost of Quality (COQ) / 质量成本
- **Prevention Costs** (预防成本): Training, documentation
- **Appraisal Costs** (评估成本): Testing, inspections
- **Failure Costs** (失败成本):
  - Internal (内部): Rework, scrap
  - External (外部): Warranty, returns

### Vendor Bid Analysis / 供应商投标分析
- Use vendor quotes as basis (以供应商报价为基础)

### Reserve Analysis / 储备分析
- **Contingency Reserves** (应急储备): For known risks (已知风险)
- **Management Reserves** (管理储备): For unknown risks (未知风险)

## 5.4 Determine Budget / 制定预算 ★★★

**Purpose / 目的:**
- Aggregate estimated costs to establish an authorized cost baseline
- 汇总估算成本以建立授权的成本基准

**Budget Components / 预算组成部分:**
```
Activity Cost Estimates
    ↓
Work Package Cost Estimates
    ↓
Control Accounts
    ↓
Project Budget
    ├── Cost Baseline (成本基准)
    │   ├── Work Package Estimates
    │   ├── Contingency Reserves (应急储备)
    │   └── Control Accounts
    └── Management Reserves (管理储备)
```

**Key Distinction / 关键区别:**
- **Cost Baseline** (成本基准): Approved budget, used for EVM
- **Project Budget** (项目预算): Cost baseline + Management reserves
- **Management Reserves** (管理储备): For unknown risks, NOT in baseline
- **Contingency Reserves** (应急储备): For known risks, IN baseline

**Funding Limit Reconciliation / 资金限制协调:**
- Align expenditure with funding availability (使支出与资金可用性一致)
- May require schedule adjustments (可能需要调整进度)

## 5.5 Control Costs / 控制成本 ★★★

**Purpose / 目的:**
- Monitor cost status and manage changes to cost baseline
- 监控成本状态，管理成本基准的变更

**Earned Value Management (EVM) / 挣值管理 ★★★**

### Basic Values / 基本值
| Value | Symbol | Description | Chinese |
|-------|--------|-------------|---------|
| Planned Value | PV | Budgeted cost for work scheduled | 计划值 |
| Earned Value | EV | Budgeted cost for work completed | 挣值 |
| Actual Cost | AC | Actual cost incurred | 实际成本 |
| Budget at Completion | BAC | Total budget | 完工预算 |

### Variance Analysis / 偏差分析
| Metric | Formula | Interpretation |
|--------|---------|----------------|
| **CV** | EV - AC | Positive = under budget (成本节约) |
| **SV** | EV - PV | Positive = ahead of schedule (进度提前) |
| **CPI** | EV / AC | > 1 = efficient (高效) |
| **SPI** | EV / PV | > 1 = ahead (提前) |

### Forecasting / 预测
| Metric | Formula | Description |
|--------|---------|-------------|
| **EAC** | BAC / CPI | Forecast at completion (典型偏差) |
| **EAC** | AC + (BAC - EV) | Forecast (非典型偏差) |
| **EAC** | AC + [(BAC-EV)/(CPI×SPI)] | Considering both indices |
| **ETC** | EAC - AC | Remaining cost |
| **VAC** | BAC - EAC | Expected variance at completion |
| **TCPI** | (BAC-EV) / (BAC-AC) | Required efficiency for BAC |
| **TCPI** | (BAC-EV) / (EAC-AC) | Required efficiency for EAC |

### Performance Index Interpretation / 绩效指数解读
```
CPI > 1, SPI > 1: Under budget, ahead of schedule ✓
CPI > 1, SPI < 1: Under budget, behind schedule
CPI < 1, SPI > 1: Over budget, ahead of schedule
CPI < 1, SPI < 1: Over budget, behind schedule ✗
```

## 5.6 Detailed EVM Examples / 挣值管理详细示例

### Example 1: Basic EVM / 基础EVM

**Project:** Build 4 walls, each estimated at $1000, total BAC = $4000
**Status Date:** End of Day 3

| Wall | Budget | Status | PV | EV | AC |
|------|--------|--------|-----|-----|-----|
| Wall 1 | $1000 | 100% done | $1000 | $1000 | $1200 |
| Wall 2 | $1000 | 100% done | $1000 | $1000 | $1100 |
| Wall 3 | $1000 | 50% done | $1000 | $500 | $700 |
| Wall 4 | $1000 | 0% done | $1000 | $0 | $0 |
| **Total** | $4000 | | $4000 | $2500 | $3000 |

**Analysis:**
- CV = 2500 - 3000 = **-500** (Over budget by $500)
- SV = 2500 - 4000 = **-1500** (Behind schedule by $1500 worth of work)
- CPI = 2500 / 3000 = **0.833** (Spending $1.20 for every $1 of work)
- SPI = 2500 / 4000 = **0.625** (Progressing at 62.5% of planned rate)
- EAC = 4000 / 0.833 = **$4800** (Projected total cost)
- ETC = 4800 - 3000 = **$1800** (Remaining cost)
- VAC = 4000 - 4800 = **-$800** (Expected overrun)

### Example 2: Project with Multiple Activities / 多活动项目

**Project with 5 activities, status at Day 10:**

| Activity | Budget | Scheduled % | Actual % | PV | EV | AC |
|----------|--------|-------------|----------|-----|-----|-----|
| A | $5000 | 100% | 100% | $5000 | $5000 | $5500 |
| B | $8000 | 100% | 80% | $8000 | $6400 | $7000 |
| C | $12000 | 60% | 50% | $7200 | $6000 | $6500 |
| D | $15000 | 20% | 25% | $3000 | $3750 | $4000 |
| E | $10000 | 0% | 0% | $0 | $0 | $0 |
| **Total** | $50000 | | | $23200 | $21150 | $23000 |

**Analysis:**
- BAC = $50,000
- CV = 21150 - 23000 = **-1850** (Over budget)
- SV = 21150 - 23200 = **-2050** (Behind schedule)
- CPI = 21150 / 23000 = **0.920**
- SPI = 21150 / 23200 = **0.912**
- EAC = 50000 / 0.920 = **$54,348**
- ETC = 54348 - 23000 = **$31,348**
- VAC = 50000 - 54348 = **-$4,348**
- TCPI = (50000-21150) / (50000-23000) = 28850 / 27000 = **1.069**

**Interpretation:** The project is over budget and behind schedule. To finish within budget, future work must be done at 106.9% efficiency.

### Example 3: Multi-Period EVM / 多期EVM

**Project tracking over 5 periods:**

| Period | PV | EV | AC | CV | SV | CPI | SPI |
|--------|-----|-----|-----|-----|-----|-----|-----|
| 1 | 100 | 90 | 110 | -20 | -10 | 0.82 | 0.90 |
| 2 | 250 | 220 | 260 | -40 | -30 | 0.85 | 0.88 |
| 3 | 450 | 400 | 480 | -80 | -50 | 0.83 | 0.89 |
| 4 | 700 | 650 | 730 | -80 | -50 | 0.89 | 0.93 |
| 5 | 1000 | 950 | 1050 | -100 | -50 | 0.90 | 0.95 |

**Trend Analysis:** CPI improving from 0.82 to 0.90, SPI improving from 0.88 to 0.95. Project is recovering but still over budget.

## 5.7 Cost Estimation Accuracy / 成本估算精度

| Type | Range | When Used |
|------|-------|-----------|
| **Rough Order of Magnitude (ROM)** | -25% to +75% | Initiation / 启动阶段 |
| **Budget Estimate** | -10% to +25% | Planning early / 规划早期 |
| **Definitive Estimate** | -5% to +10% | Detailed planning / 详细规划 |

**Accuracy depends on:** Project phase, available information, estimator expertise

## 5.8 Value Analysis / 价值分析

**Definition / 定义:**
- A technique to **reduce costs** while maintaining functionality (在保持功能的同时降低成本)
- Also called **Value Engineering** (也叫价值工程)

**Formula / 公式:**
- Value = Function / Cost
- To increase value: increase function, decrease cost, or both

**Application / 应用:**
- Review each component (审查每个组件)
- Ask: Can we get same function for less cost? (能否以更低成本获得相同功能?)
- Can we add function for same cost? (能否以相同成本增加功能?)

## 5.9 Life-Cycle Costing / 生命周期成本

**Definition / 定义:**
- Consider **total cost of ownership**, not just project costs (考虑总拥有成本，不仅是项目成本)

**Components / 组成部分:**
- **Project costs** (项目成本): Development, implementation
- **Operating costs** (运营成本): Maintenance, support
- **Disposal costs** (处置成本): Decommissioning, disposal

**Example / 示例:**
- Software project: $500K development + $200K/year maintenance × 5 years = $1.5M total

## 5.10 Key Formulas / 关键公式汇总 ★★★

| Formula | Description |
|---------|-------------|
| CV = EV - AC | Cost Variance / 成本偏差 |
| SV = EV - PV | Schedule Variance / 进度偏差 |
| CPI = EV / AC | Cost Performance Index / 成本绩效指数 |
| SPI = EV / PV | Schedule Performance Index / 进度绩效指数 |
| EAC = BAC / CPI | Estimate at Completion (typical) / 完工估算 |
| EAC = AC + (BAC - EV) | EAC (atypical variance) |
| EAC = AC + [(BAC-EV)/(CPI×SPI)] | EAC (combined) |
| ETC = EAC - AC | Estimate to Complete / 完工尚需估算 |
| VAC = BAC - EAC | Variance at Completion / 完工偏差 |
| TCPI = (BAC-EV) / (BAC-AC) | To-Complete Performance Index |
| tE = (tO + 4tM + tP) / 6 | PERT estimate |
| σ = (tP - tO) / 6 | Standard deviation |
| Value = Function / Cost | Value Analysis |

## 5.11 Key Terms / 关键术语

| English | Chinese | Definition |
|---------|---------|------------|
| Cost Baseline | 成本基准 | Approved budget for measuring performance |
| BAC | 完工预算 | Total budget at completion |
| Contingency Reserve | 应急储备 | For known risks (in baseline) |
| Management Reserve | 管理储备 | For unknown risks (not in baseline) |
| Direct Cost | 直接成本 | Directly attributable to project |
| Indirect Cost | 间接成本 | Not directly attributable |
| Sunk Cost | 沉没成本 | Already spent, unrecoverable |
| Life-Cycle Cost | 生命周期成本 | Total cost of ownership |
| Value Analysis | 价值分析 | Reduce cost while maintaining function |
| ROM | 粗略量级估算 | -25% to +75% accuracy |
| Definitive Estimate | 确定性估算 | -5% to +10% accuracy |
| Earned Value | 挣值 | Budgeted cost of work completed |
| Cost Variance | 成本偏差 | EV - AC |
| Cost Performance Index | 成本绩效指数 | EV / AC |

---

*Source: Chapter5-Cost management.pdf (85 pages) / 来源：第5章-成本管理.pdf*
