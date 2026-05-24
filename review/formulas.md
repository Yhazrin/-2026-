---
title: "Formulas Cheat Sheet / 公式速查表"
type: reference
tags: [formulas, EVM, PERT, NPV, communication]
---

# Formulas Cheat Sheet / 公式速查表 ★★★

## 1. Earned Value Management (EVM) / 挣值管理

### Basic Values / 基本值
| Symbol | Name | Chinese | Formula |
|--------|------|---------|---------|
| **PV** | Planned Value | 计划值 | Budget for scheduled work |
| **EV** | Earned Value | 挣值 | Budget for completed work |
| **AC** | Actual Cost | 实际成本 | Actual cost incurred |
| **BAC** | Budget at Completion | 完工预算 | Total project budget |

### Variances / 偏差
| Formula | Name | Chinese | Good When |
|---------|------|---------|-----------|
| **CV = EV - AC** | Cost Variance | 成本偏差 | > 0 |
| **SV = EV - PV** | Schedule Variance | 进度偏差 | > 0 |

### Performance Indices / 绩效指数
| Formula | Name | Chinese | Good When |
|---------|------|---------|-----------|
| **CPI = EV / AC** | Cost Performance Index | 成本绩效指数 | > 1 |
| **SPI = EV / PV** | Schedule Performance Index | 进度绩效指数 | > 1 |

**Memory Aid / 记忆口诀:**
- **EV is always first** (EV永远在前面)
- **Over/Under = EV minus** (差值用减法)
- **Index = EV divided by** (指数用除法)
- **Cost uses AC, Schedule uses PV** (成本用AC，进度用PV)

### Forecasting / 预测
| Formula | Name | Chinese | When to Use |
|---------|------|---------|-------------|
| **EAC = BAC / CPI** | Estimate at Completion | 完工估算 | Typical variance |
| **EAC = AC + (BAC - EV)** | EAC | 完工估算 | Atypical variance |
| **EAC = AC + (BAC-EV)/(CPI×SPI)** | EAC | 完工估算 | Both indices |
| **ETC = EAC - AC** | Estimate to Complete | 完工尚需估算 | Remaining cost |
| **VAC = BAC - EAC** | Variance at Completion | 完工偏差 | Expected overrun |
| **TCPI = (BAC-EV)/(BAC-AC)** | To-Complete Perf Index | 完工尚需绩效指数 | Required efficiency |

## 2. PERT (Program Evaluation and Review Technique) / 计划评审技术

### Duration Estimation / 持续时间估算
| Formula | Distribution |
|---------|-------------|
| **tE = (tO + 4tM + tP) / 6** | Beta (PERT) |
| **tE = (tO + tM + tP) / 3** | Triangular |

Where:
- **tO** = Optimistic / 乐观
- **tM** = Most Likely / 最可能
- **tP** = Pessimistic / 悲观

### Standard Deviation and Variance / 标准差和方差
| Formula | Description |
|---------|-------------|
| **σ = (tP - tO) / 6** | Standard deviation |
| **σ² = [(tP - tO) / 6]²** | Variance |
| **σ_project = √(Σσ²_activities)** | Project std dev (critical path) |

### Probability / 概率
| Range | Probability |
|-------|-------------|
| tE ± 1σ | 68.26% |
| tE ± 2σ | 95.46% |
| tE ± 3σ | 99.73% |

**Z-score:** Z = (T - tE) / σ

## 3. Schedule Calculations / 进度计算

### Forward Pass / 正推法
| Formula | Description |
|---------|-------------|
| **ES = max(EF of predecessors)** | Early Start |
| **EF = ES + Duration - 1** | Early Finish |

### Backward Pass / 逆推法
| Formula | Description |
|---------|-------------|
| **LF = min(LS of successors)** | Late Finish |
| **LS = LF - Duration + 1** | Late Start |

### Float / 浮动时间
| Formula | Description |
|---------|-------------|
| **Total Float = LS - ES = LF - EF** | Total Float |
| **Free Float = ES(next) - EF(current) - 1** | Free Float |

## 4. Project Selection / 项目选择

### Net Present Value (NPV) / 净现值
```
NPV = Σ [Cash Flow / (1+r)^t] - Initial Investment
```
- **NPV > 0** → Accept (接受)
- **Higher NPV is better** (NPV越高越好)

### Internal Rate of Return (IRR) / 内部收益率
- Discount rate where **NPV = 0**
- **IRR > required rate** → Accept
- **Higher IRR is better**

### Return on Investment (ROI) / 投资回报率
```
ROI = (Net Profit / Investment) × 100%
```
- **Higher ROI is better**

### Payback Period / 回收期
```
Payback Period = Investment / Annual Cash Flow
```
- **Shorter is better**

### Benefit-Cost Ratio (BCR) / 效益成本比
```
BCR = Total Benefits / Total Costs
```
- **BCR > 1** → Benefits exceed costs

## 5. Communication / 沟通

### Communication Channels / 沟通渠道
```
Channels = n(n-1) / 2
```

| n (stakeholders) | Channels |
|------------------|----------|
| 2 | 1 |
| 3 | 3 |
| 5 | 10 |
| 10 | 45 |
| 15 | 105 |
| 20 | 190 |
| 50 | 1,225 |

## 6. Risk / 风险

### Expected Monetary Value (EMV) / 预期货币价值
```
EMV = Probability × Impact
```

### Risk Score / 风险值
```
Risk Score = Probability × Impact
```

## 7. Quality / 质量

### Six Sigma / 六西格玛
- **3.4 defects per million opportunities (DPMO)**
- **99.99966% defect-free**

### Control Limits / 控制限
```
UCL = Mean + 3σ
LCL = Mean - 3σ
```

### Cost of Quality / 质量成本
```
Total COQ = Prevention + Appraisal + Internal Failure + External Failure
```

## 8. Quick Memory Aids / 速记口诀

### EVM Variance / EVM偏差
> "**E**arned **V**alue **M**inus **A**ctual = **C**ost"
> "**E**arned **V**alue **M**inus **P**lanned = **S**chedule"
>
> CV = EV - AC
> SV = EV - PV

### EVM Index / EVM指数
> "**E**arned **V**alue **D**ivided **B**y **A**ctual = **C**ost Index"
> "**E**arned **V**alue **D**ivided **B**y **P**lanned = **S**chedule Index"
>
> CPI = EV / AC
> SPI = EV / PV

### Good vs Bad / 好与坏
> Variance: **Positive = Good** (正值=好)
> Index: **Greater than 1 = Good** (>1=好)

### Contract Risk / 合同风险
> **FFP** = Seller risk (卖方风险)
> **Cost Plus** = Buyer risk (买方风险)
> **T&M** = Shared risk (共担风险)

---

*All formulas from Chapters 1-10 / 所有公式来自第1-10章*
