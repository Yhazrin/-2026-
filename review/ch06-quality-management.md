---
chapter: 6
title: "Quality Management / 项目质量管理"
source: "Chapter6-Quality Management.pdf"
pages: 56
tags: [quality, QA, QC, TQM, Six-Sigma, control-charts, fishbone, Pareto, cost-of-quality, Malcolm-Baldrige]
---

# Chapter 6: Quality Management / 项目质量管理

## 6.1 Overview / 概述

**Definition / 定义:**
- Includes the processes for incorporating the organization's quality policy regarding planning, managing, and controlling project and product quality requirements, in order to meet stakeholder expectations.
- 包括将组织的质量政策融入规划、管理和控制项目及产品质量要求的过程，以满足干系人期望。

**Processes (3 total) / 三个过程:**
1. **Plan Quality Management** (规划质量管理) — Planning
2. **Manage Quality** (管理质量) — Executing (QA)
3. **Control Quality** (控制质量) — M&C (QC)

**Key Definitions / 关键定义:**
- **Quality** (质量): Degree to which a set of characteristics fulfills requirements
- **Grade** (等级): Category assigned to products with same functional use but different technical characteristics
- **Precision** (精确度): Repeated measurements are close to each other (重复测量彼此接近)
- **Accuracy** (准确度): Measured value is close to true value (测量值接近真实值)

**Quality vs Grade / 质量与等级:**
- **Low quality is always a problem** (低质量总是问题)
- **Low grade may not be a problem** (低等级可能不是问题)
- Example: Budget hotel (low grade, high quality) vs Luxury hotel with defects (high grade, low quality)

## 6.2 Quality Management Theories / 质量管理理论

### W. Edwards Deming / 戴明
- **PDCA Cycle** (PDCA循环): Plan → Do → Check → Act
- **14 Points of Management** (管理14要点)
- Focus on **continuous improvement** (持续改进)
- **85/15 Rule**: 85% of problems are management's responsibility
- **Special vs Common Causes** (特殊原因与一般原因)

### Joseph Juran / 朱兰
- **Quality Trilogy** (质量三部曲): Quality Planning, Quality Control, Quality Improvement
- **Fitness for Use** (适用性)
- **80/20 Rule** (帕累托原则): 80% of problems from 20% of causes

### Philip Crosby / 克劳斯比
- **Zero Defects** (零缺陷)
- **Quality is Free** (质量是免费的): Prevention costs less than failure
- **Conformance to Requirements** (符合要求)

### Kaoru Ishikawa / 石川馨
- **Fishbone Diagram** (鱼骨图/石川图): Cause-and-effect analysis
- **Quality Circles** (质量圈)
- **Company-wide Quality Control** (全公司质量管理)

### Genichi Taguchi / 田口玄一
- **Taguchi Loss Function** (田口损失函数)
- **Robust Design** (健壮设计)

### Armand Feigenbaum / 费根鲍姆
- **Total Quality Control** (全面质量控制)
- **Total Quality Management (TQM)**

## 6.3 Plan Quality Management / 规划质量管理

**Purpose / 目的:**
- Identify quality requirements and standards (识别质量要求和标准)
- Document how to demonstrate compliance (记录如何证明合规)

**Tools & Techniques / 工具与技术:**

### Cost-Benefit Analysis / 成本效益分析
- Benefits: Less rework, higher productivity, lower costs, increased satisfaction

### Cost of Quality (COQ) / 质量成本 ★★★

**Categories / 类别:**
```
Total Cost of Quality
├── Cost of Conformance (一致性成本)
│   ├── Prevention Costs (预防成本)
│   │   ├── Training
│   │   ├── Document processes
│   │   ├── Equipment
│   │   └── Time to do it right
│   └── Appraisal Costs (评估成本)
│       ├── Testing
│       ├── Destructive testing loss
│       └── Inspections
└── Cost of Non-Conformance (非一致性成本)
    ├── Internal Failure (内部失败)
    │   ├── Rework
    │   ├── Scrap
    │   └── Re-testing
    └── External Failure (外部失败)
        ├── Liabilities
        ├── Warranty work
        ├── Lost business
        └── Complaint handling
```

**Key Insight / 关键洞察:**
- **Prevention is cheaper than detection** (预防比检测更便宜)
- **Internal failure is cheaper than external failure** (内部失败比外部失败更便宜)
- Invest in prevention to reduce total COQ (投资预防以降低总质量成本)

### Seven Basic Quality Tools / 七种基本质量工具 ★★★

**1. Cause-and-Effect Diagram (Ishikawa/Fishbone) / 因果图(石川图/鱼骨图)**
- Identifies root causes of problems (识别问题根本原因)
- Categories: People, Methods, Machines, Materials, Measurements, Environment
- 类别：人员、方法、机器、材料、测量、环境

**2. Flowcharts (Process Diagrams) / 流程图**
- Shows process steps and decision points (显示过程步骤和决策点)
- Helps identify where problems occur (帮助识别问题发生处)

**3. Check Sheets (Tally Sheets) / 检查表(计数表)**
- Used to collect data systematically (用于系统收集数据)
- Count occurrences of defects (计数缺陷出现次数)

**4. Pareto Diagrams / 帕累托图 ★★★**
- Based on **80/20 rule** (基于80/20法则)
- **Bar chart** showing frequency of defects (显示缺陷频率的条形图)
- **Cumulative line** (累计线)
- Focus on **vital few** vs trivial many (关注关键少数)

**5. Histograms / 直方图**
- Shows distribution of data (显示数据分布)
- Bar chart of frequency distribution (频率分布条形图)

**6. Control Charts / 控制图 ★★★**
- Shows process stability over time (显示过程随时间的稳定性)
- **Upper Control Limit (UCL)** (上控制限)
- **Lower Control Limit (LCL)** (下控制限)
- **Mean** (均值)
- **Out of control** if point beyond limits or non-random pattern (超出限制或非随机模式即失控)

**Control Chart Rules / 控制图规则:**
- Point beyond UCL or LCL (点超出UCL或LCL)
- 7 consecutive points on one side of mean (连续7点在均值一侧)
- 7 consecutive points increasing or decreasing (连续7点递增或递减)

**7. Scatter Diagrams / 散点图**
- Shows relationship between two variables (显示两个变量之间的关系)
- Positive correlation, negative correlation, or no correlation (正相关、负相关或无相关)

### Additional Tools / 其他工具
- **Benchmarking** (标杆对照)
- **Design of Experiments (DOE)** (实验设计)
- **Statistical Sampling** (统计抽样)
- **Brainstorming** (头脑风暴)
- **Force Field Analysis** (力场分析)

## 6.4 Manage Quality / 管理质量 (Quality Assurance / 质量保证)

**Purpose / 目的:**
- Translate quality management plan into quality activities (将质量管理计划转化为质量活动)
- Ensure processes are adequate (确保过程充分)
- **Process-oriented** (面向过程)

**Key Activities / 关键活动:**
- Quality audits (质量审计)
- Process analysis (过程分析)
- Design for X (面向X的设计)
- Problem solving (问题解决)

**Quality Audits / 质量审计:**
- Structured, independent review (结构化、独立的审查)
- Verify compliance with policies, processes, procedures (验证合规)
- Identify good practices and improvements (识别最佳实践和改进)
- **Prevent defects** through process improvement (通过过程改进预防缺陷)

**Design for X (DfX) / 面向X设计:**
- Design for Manufacturability (面向可制造性设计)
- Design for Testability (面向可测试性设计)
- Design for Reliability (面向可靠性设计)

## 6.5 Control Quality / 控制质量 (Quality Control / 质量控制)

**Purpose / 目的:**
- Monitor and record results of quality activities (监控和记录质量活动结果)
- Assess performance and recommend changes (评估绩效并建议变更)
- **Product-oriented** (面向产品)

**Key Activities / 关键活动:**
- Inspection (检验)
- Testing (测试)
- Statistical sampling (统计抽样)
- Review of deliverables (审查可交付成果)

**Inspection Types / 检验类型:**
- **Peer Review** (同行评审): Review by colleagues
- **Walkthrough** (走查): Author leads
- **Inspection** (审查): Formal, structured
- **Audit** (审计): Independent verification

**Key Outputs / 关键输出:**
- **Verified Deliverables** (已验证的可交付成果)
- **Quality Reports** (质量报告)
- **Test and Evaluation Documents** (测试和评估文件)

## 6.6 Malcolm Baldrige National Quality Award / 马尔科姆·波多里奇国家质量奖

**Criteria Categories / 评审标准类别:**
1. **Leadership** (领导力): Senior leaders' governance,社会责任
2. **Strategy** (战略): Strategic planning, action plans
3. **Customers** (顾客): Customer engagement, voice of customer
4. **Measurement, Analysis, Knowledge Management** (测量、分析和知识管理)
5. **Workforce** (劳动力): Workforce engagement, environment
6. **Operations** (运营): Work systems, process management
7. **Results** (结果): Product, customer, workforce, leadership, financial, operational results

## 6.7 Six Sigma / 六西格玛

**Definition / 定义:**
- Data-driven methodology to **eliminate defects** (数据驱动的消除缺陷方法)
- Goal: **3.4 defects per million opportunities** (目标：每百万机会3.4个缺陷)
- **99.99966% defect-free** (99.99966%无缺陷)

**DMAIC Process / DMAIC过程:**
1. **Define** (定义): Define the problem, goals, scope
2. **Measure** (测量): Measure current performance
3. **Analyze** (分析): Analyze data to find root causes
4. **Improve** (改进): Implement solutions
5. **Control** (控制): Monitor and sustain improvements

**Six Sigma Roles / 六西格玛角色:**
- **Champion** (倡导者): Senior leader, removes barriers
- **Master Black Belt** (大黑带): Full-time coach, trainer
- **Black Belt** (黑带): Full-time project leader
- **Green Belt** (绿带): Part-time, works on projects
- **Yellow Belt** (黄带): Basic awareness

## 6.8 QA vs QC Comparison / 质量保证与质量控制对比

| Aspect | QA (Quality Assurance) | QC (Quality Control) |
|--------|----------------------|---------------------|
| **Focus** | Process / 过程 | Product / 产品 |
| **Objective** | Prevent defects / 预防缺陷 | Detect defects / 检测缺陷 |
| **When** | During execution / 执行过程中 | After production / 生产后 |
| **Orientation** | Proactive / 主动 | Reactive / 被动 |
| **Methods** | Audits, process review | Inspection, testing |
| **Responsibility** | Everyone | QC team |
| **Scope** | Organization-wide | Project-specific |
| **Type** | Management function | Verification function |

## 6.9 Statistical Concepts / 统计概念

**Probability / 概率:**
- **Mutually Exclusive** (互斥): Cannot occur simultaneously
- **Independent** (独立): One event doesn't affect another
- **Normal Distribution** (正态分布): Bell curve, 68-95-99.7 rule

**Sampling Types / 抽样类型:**
- **Attribute Sampling** (属性抽样): Conforming or not (合格或不合格)
- **Variable Sampling** (变量抽样): Degree of conformity (合格程度)
- **Random Sampling** (随机抽样): Each item has equal chance
- **Stratified Sampling** (分层抽样): Divide into subgroups, sample from each
- **Systematic Sampling** (系统抽样): Every nth item

**Statistical Terms / 统计术语:**
- **Mean** (均值): Average value
- **Median** (中位数): Middle value
- **Mode** (众数): Most frequent value
- **Standard Deviation** (标准差): Measure of spread
- **Variance** (方差): Square of standard deviation

## 6.10 Kaizen / 改善

**Definition / 定义:**
- Japanese concept of **continuous improvement** (日式持续改进理念)
- Small, incremental improvements (小的、渐进的改进)
- Everyone participates (全员参与)

**Types / 类型:**
- **Kaizen** (改善): Continuous improvement
- **Kaikaku** (改革): Radical improvement
- **Kakushin** (革新): Innovation/transformation

## 6.11 Key Terms / 关键术语

| English | Chinese | Definition |
|---------|---------|------------|
| Quality | 质量 | Degree of conformance to requirements |
| Grade | 等级 | Category of functional use |
| Precision | 精确度 | Repeatability of measurements |
| Accuracy | 准确度 | Closeness to true value |
| QA | 质量保证 | Process-oriented, prevention |
| QC | 质量控制 | Product-oriented, detection |
| COQ | 质量成本 | Total cost of quality |
| Prevention Cost | 预防成本 | Cost to prevent defects |
| Appraisal Cost | 评估成本 | Cost to detect defects |
| Internal Failure | 内部失败 | Defects found before delivery |
| External Failure | 外部失败 | Defects found after delivery |
| Pareto Diagram | 帕累托图 | 80/20 rule visualization |
| Control Chart | 控制图 | Process stability tool |
| Fishbone Diagram | 鱼骨图 | Root cause analysis |
| UCL | 上控制限 | Upper control limit |
| LCL | 下控制限 | Lower control limit |
| TQM | 全面质量管理 | Total Quality Management |
| Six Sigma | 六西格玛 | 3.4 DPMO methodology |
| DMAIC | DMAIC | Define-Measure-Analyze-Improve-Control |
| Kaizen | 改善 | Continuous improvement |
| PDCA | PDCA | Plan-Do-Check-Act |
| ISO | 国际标准化组织 | International Standards Organization |

---

*Source: Chapter6-Quality Management.pdf (56 pages) / 来源：第6章-质量管理.pdf*
