---
chapter: 4
title: "Time Management / 项目时间管理"
source: "Chapter4-Time management.pdf"
pages: 102
tags: [time, schedule, CPM, PERT, Gantt, network-diagram, crashing, fast-tracking, critical-path, float]
---

# Chapter 4: Time Management / 项目时间管理

## 4.1 Overview / 概述

**Definition / 定义:**
- Includes the processes to manage **timely completion** of the project.
- 包括管理项目**按时完成**的过程。

**Processes (6 total) / 六个过程:**
1. **Plan Schedule Management** (规划进度管理) — Planning
2. **Define Activities** (定义活动) — Planning
3. **Sequence Activities** (排列活动顺序) — Planning
4. **Estimate Activity Durations** (估算活动持续时间) — Planning
5. **Develop Schedule** (制定进度计划) — Planning
6. **Control Schedule** (控制进度) — M&C

## 4.2 Plan Schedule Management / 规划进度管理

**Purpose / 目的:**
- Establish policies, procedures, and documentation for planning, managing, executing, and controlling the project schedule
- 建立规划、管理、执行和控制项目进度的政策、程序和文档

**Key Outputs / 关键输出:**
- **Schedule Management Plan** (进度管理计划): How to develop, manage, execute, control schedule
- Includes: Scheduling methodology, tools, accuracy levels, control thresholds, performance measures

## 4.3 Define Activities / 定义活动

**Purpose / 目的:**
- Identify and document specific actions to produce project deliverables
- 识别和记录为产出项目可交付成果所需的具体行动

**Key Concept / 关键概念:**
- **Decomposition** (分解): Breaking work packages into activities (将工作包分解为活动)
- **Activity** = Smallest unit of work in schedule (活动 = 进度计划中的最小工作单元)

**Tools & Techniques / 工具与技术:**
- Decomposition (分解)
- Rolling wave planning (滚动式规划): Plan near-term in detail, future at higher level
- Expert judgment (专家判断)

**Outputs / 输出:**
- **Activity List** (活动清单): All schedule activities required
- **Activity Attributes** (活动属性): Duration, predecessors, successors, constraints
- **Milestone List** (里程碑清单): Significant points with zero duration

## 4.4 Sequence Activities / 排列活动顺序

**Purpose / 目的:**
- Identify and document logical relationships among activities
- 识别和记录活动之间的逻辑关系

**Precedence Diagramming Method (PDM) / 前导图法 (PDM) ★★★**

**Four Dependency Types / 四种依赖关系:**
| Type | Name | Chinese | Description |
|------|------|---------|-------------|
| **FS** | Finish-to-Start | 完成到开始 | B starts after A finishes (most common) |
| **SS** | Start-to-Start | 开始到开始 | B starts when A starts |
| **FF** | Finish-to-Finish | 完成到完成 | B finishes when A finishes |
| **SF** | Start-to-Finish | 开始到完成 | B finishes when A starts (rarest) |

**Network Diagram Example / 网络图示例:**
```
[Start] → [A] → [B] → [D] → [End]
               ↘ [C] ↗
```
- A → B (FS): B starts after A finishes
- A → C (FS): C starts after A finishes
- B → D (FS): D starts after B finishes
- C → D (FS): D starts after C finishes

**Dependency Types / 依赖类型:**
- **Mandatory** (强制性): Hard logic — inherent in the work (硬逻辑——工作固有的)
- **Discretionary** (选择性): Soft logic — preferred sequence (软逻辑——首选顺序)
- **External** (外部): Involves relationships outside the project
- **Internal** (内部): Relationships within the project

**Leads and Lags / 提前量和滞后量:**
- **Lead** (提前量): Allow successor to start before predecessor finishes (允许后续活动提前开始)
  - Example: FS with 2-day lead = successor starts 2 days before predecessor finishes
- **Lag** (滞后量): Delay between predecessor and successor (后续活动的延迟)
  - Example: FS with 3-day lag = successor starts 3 days after predecessor finishes

## 4.5 Estimate Activity Durations / 估算活动持续时间

**Tools & Techniques / 工具与技术:**

### Expert Judgment / 专家判断
- Based on historical information and expertise

### Analogous Estimating / 类比估算
- Use similar past projects (使用类似的历史项目)
- **Top-down** approach (自上而下方法)
- **Less accurate** but faster (不太准确但更快)
- Best when limited information available

### Parametric Estimating / 参数估算
- Use statistical relationships (使用统计关系)
- Example: Cost per square foot, lines of code per day
- **More accurate** than analogous (比类比估算更准确)

### Three-Point Estimating / 三点估算 ★★★
- **Three estimates:**
  - **tO** (Optimistic / 乐观): Best-case scenario
  - **tM** (Most Likely / 最可能): Most likely scenario
  - **tP** (Pessimistic / 悲观): Worst-case scenario

- **PERT (Beta Distribution):**
  ```
  tE = (tO + 4tM + tP) / 6
  σ = (tP - tO) / 6
  σ² = [(tP - tO) / 6]²
  ```

- **Triangular Distribution:**
  ```
  tE = (tO + tM + tP) / 3
  ```

**PERT Example / PERT示例:**
- tO = 4 weeks, tM = 6 weeks, tP = 14 weeks
- tE = (4 + 4×6 + 14) / 6 = (4 + 24 + 14) / 6 = 42 / 6 = **7 weeks**
- σ = (14 - 4) / 6 = 10 / 6 = **1.67 weeks**
- σ² = (1.67)² = **2.79**

**Standard Deviation Application / 标准差应用:**
- 1σ = 68.26% probability
- 2σ = 95.46% probability
- 3σ = 99.73% probability

**Example:** If tE = 7 weeks, σ = 1.67 weeks
- 68.26% confident: 7 ± 1.67 → 5.33 to 8.67 weeks
- 95.46% confident: 7 ± 3.34 → 3.66 to 10.34 weeks
- 99.73% confident: 7 ± 5.01 → 1.99 to 12.01 weeks

### Bottom-Up Estimating / 自下而上估算
- Estimate each activity individually, then aggregate (单独估算每个活动，然后汇总)
- **Most accurate** but time-consuming (最准确但耗时)

## 4.6 Develop Schedule / 制定进度计划 ★★★

**Key Techniques / 关键技术:**

### Critical Path Method (CPM) / 关键路径法 (CPM) ★★★

**Definition / 定义:**
- The **longest path** through the network diagram (网络图中的最长路径)
- Determines the **shortest project duration** (决定项目最短工期)
- **Zero float** on critical path (关键路径上浮动时间为零)

**Forward Pass / 正推法 (计算最早开始/完成):**
- **ES** (Early Start / 最早开始) = Maximum EF of all predecessors
- **EF** (Early Finish / 最早完成) = ES + Duration - 1

**Backward Pass / 逆推法 (计算最晚开始/完成):**
- **LF** (Late Finish / 最晚完成) = Minimum LS of all successors
- **LS** (Late Start / 最晚开始) = LF - Duration + 1

**Float Calculation / 浮动时间计算:**
- **Total Float** (总浮动时间) = LS - ES = LF - EF
- **Free Float** (自由浮动时间) = ES of next activity - EF of current - 1
- Activities with **zero float** are on the **critical path** (零浮动时间的活动在关键路径上)

**CPM Example from Slides / 课件中的CPM示例:**

| Activity | Duration | Predecessors |
|----------|----------|-------------|
| A | 2 | - |
| B | 3 | - |
| C | 4 | A |
| D | 2 | B |
| E | 1 | C, D |
| F | 3 | E |

**Forward Pass:**
```
A: ES=1, EF=2
B: ES=1, EF=3
C: ES=3, EF=6 (after A)
D: ES=4, EF=5 (after B, FS with lag)
E: ES=7, EF=7 (after C and D, max EF+1)
F: ES=8, EF=10 (after E)
```

**Backward Pass:**
```
F: LF=10, LS=8
E: LF=7, LS=7
D: LF=6, LS=5
C: LF=6, LS=3
B: LF=4, LS=2
A: LF=2, LS=1
```

**Critical Path: A → C → E → F** (Duration = 10)

### Schedule Compression / 进度压缩 ★★★

**Crashing / 赶工:**
- Add resources to critical path activities (为关键路径活动增加资源)
- **Increases cost** (增加成本)
- May not always work (不一定总是有效)
- Choose lowest-cost option (选择成本最低的选项)
- **Example:** Add more developers to finish coding faster

**Fast Tracking / 快速跟进:**
- Perform activities in parallel that were originally sequential (并行执行原本顺序的活动)
- **Increases risk** (增加风险)
- May cause rework (可能导致返工)
- **Example:** Start testing before coding is complete

**Comparison / 对比:**
| Aspect | Crashing | Fast Tracking |
|--------|----------|---------------|
| Method | Add resources | Parallel execution |
| Cost Impact | Increases | May increase |
| Risk Impact | May increase | Increases |
| When to use | Have budget/resources | Activities can overlap |

### Resource Optimization / 资源优化

**Resource Leveling / 资源平衡:**
- Adjust schedule to balance resource demand (调整进度以平衡资源需求)
- Used when resources are **over-allocated** (资源过度分配时使用)
- **May extend project duration** (可能延长项目工期)

**Resource Smoothing / 资源平滑:**
- Adjust activities within their float (在浮动时间内调整活动)
- **Does not extend project duration** (不延长项目工期)
- Only uses free float (只使用自由浮动时间)

### Gantt Charts / 甘特图

**Purpose / 目的:**
- Visual representation of schedule (进度的可视化表示)
- Shows activities, durations, dependencies (显示活动、持续时间、依赖关系)
- Easy to understand (易于理解)

**Advantages / 优点:**
- Visual and intuitive (直观)
- Shows progress vs plan (显示进度与计划的比较)
- Easy to communicate (易于沟通)

**Disadvantages / 缺点:**
- Can be complex for large projects (大型项目可能复杂)
- Doesn't show dependencies clearly (依赖关系不够清晰)
- Doesn't show critical path (不显示关键路径)

### Critical Chain Method / 关键链法

**Definition / 定义:**
- Modified CPM that accounts for **limited resources** (考虑有限资源的改进CPM)
- Uses **buffers** instead of float (使用缓冲而不是浮动时间)

**Buffer Types / 缓冲类型:**
- **Project Buffer** (项目缓冲): At end of critical chain (在关键链末尾)
- **Feeding Buffer** (汇入缓冲): Where non-critical chains feed into critical chain (非关键链汇入关键链处)
- **Resource Buffer** (资源缓冲): Before critical chain activities that need resources

## 4.7 Control Schedule / 控制进度

**Purpose / 目的:**
- Monitor schedule status and manage changes (监控进度状态并管理变更)

**Tools & Techniques / 工具与技术:**
- **Earned Value Management** (挣值管理): Use SPI to measure schedule performance
- **Trend Analysis** (趋势分析): Forecast future performance
- **Variance Analysis** (偏差分析): Compare actual vs planned
- **Schedule Compression** (进度压缩): Crashing and fast tracking

**Key Metrics / 关键指标:**
- **SPI** = EV / PV (Schedule Performance Index)
- **SV** = EV - PV (Schedule Variance)
- **SPI < 1** → Behind schedule (进度落后)
- **SPI > 1** → Ahead of schedule (进度提前)

## 4.8 Network Diagram Examples from Slides / 课件中的网络图示例

### Example 1: Simple Network / 简单网络

```
[Start] → [A,2] → [B,3] → [D,4] → [End]
              ↘       ↗
              [C,5] → [E,2]
```

**Forward Pass:**
- A: ES=1, EF=2
- B: ES=3, EF=5 (FS with A)
- C: ES=3, EF=7 (FS with A)
- D: ES=6, EF=9 (FS with B)
- E: ES=8, EF=9 (FS with C)

**Critical Path: A → C → E → End** (Duration = 9)

### Example 2: Complex Network / 复杂网络

| Activity | Duration | Predecessors |
|----------|----------|-------------|
| A | 3 | - |
| B | 4 | - |
| C | 5 | A |
| D | 6 | B |
| E | 2 | C, D |
| F | 4 | E |
| G | 3 | E |

**Network Diagram:**
```
[Start] → [A,3] → [C,5] → [E,2] → [F,4] → [End]
   ↓         ↓                ↓
  [B,4] → [D,6] →→→↗      [G,3] → [End]
```

**Forward Pass:**
- A: ES=1, EF=3
- B: ES=1, EF=4
- C: ES=4, EF=8
- D: ES=5, EF=10
- E: ES=11, EF=12 (after both C and D, max(8,10)+1)
- F: ES=13, EF=16
- G: ES=13, EF=15

**Critical Path: B → D → E → F** (Duration = 16)

### Example 3: PERT Calculation / PERT计算

| Activity | tO | tM | tP | tE | σ |
|----------|----|----|-----|-----|---|
| A | 2 | 4 | 6 | 4.0 | 0.67 |
| B | 3 | 5 | 13 | 6.0 | 1.67 |
| C | 1 | 3 | 5 | 3.0 | 0.67 |
| D | 4 | 6 | 8 | 6.0 | 0.67 |

**Project Duration:**
- Critical Path: A → B → D
- tE(project) = 4.0 + 6.0 + 6.0 = **16.0 days**
- σ(project) = √(0.67² + 1.67² + 0.67²) = √(0.45 + 2.79 + 0.45) = √3.69 = **1.92 days**

**Probability Questions / 概率问题:**
- 95% confidence: 16.0 ± 1.96 × 1.92 = 16.0 ± 3.76 → **12.24 to 19.76 days**
- What is probability of finishing in 18 days?
  - Z = (18 - 16.0) / 1.92 = 1.04
  - P(Z ≤ 1.04) ≈ 85.1%

## 4.9 Activity on Arrow (AOA) vs Activity on Node (AON)

| Aspect | AOA (箭线图) | AON (前导图) |
|--------|-------------|-------------|
| Activities | On arrows | On nodes |
| Events | At nodes | Not explicit |
| Dummy Activities | Required | Not needed |
| Modern Use | Rare | Standard |
| Also called | ADM | PDM |

**AON is preferred** — easier to draw, no dummy activities needed.

## 4.10 Key Formulas / 关键公式汇总 ★★★

| Formula | Usage |
|---------|-------|
| tE = (tO + 4tM + tP) / 6 | PERT expected duration / PERT期望持续时间 |
| σ = (tP - tO) / 6 | Standard deviation / 标准差 |
| σ² = [(tP - tO) / 6]² | Variance / 方差 |
| ES = max(EF of predecessors) | Early Start / 最早开始 |
| EF = ES + Duration - 1 | Early Finish / 最早完成 |
| LF = min(LS of successors) | Late Finish / 最晚完成 |
| LS = LF - Duration + 1 | Late Start / 最晚开始 |
| Total Float = LS - ES = LF - EF | Total Float / 总浮动时间 |
| Free Float = ES(next) - EF(current) - 1 | Free Float / 自由浮动时间 |
| Z = (T - tE) / σ | Z-score for probability |
| SPI = EV / PV | Schedule Performance Index |
| SV = EV - PV | Schedule Variance |

## 4.11 Key Terms / 关键术语

| English | Chinese | Definition |
|---------|---------|------------|
| Critical Path | 关键路径 | Longest path, zero float |
| Float/Slack | 浮动时间/时差 | Time an activity can be delayed |
| Lead | 提前量 | Successor starts early |
| Lag | 滞后量 | Delay between activities |
| Crashing | 赶工 | Add resources to shorten duration |
| Fast Tracking | 快速跟进 | Parallel execution of activities |
| PERT | 计划评审技术 | Three-point estimating technique |
| Gantt Chart | 甘特图 | Bar chart showing schedule |
| Network Diagram | 网络图 | Shows activity dependencies |
| Milestone | 里程碑 | Significant event with zero duration |
| Resource Leveling | 资源平衡 | Balance resource allocation |
| Resource Smoothing | 资源平滑 | Adjust within float |
| Critical Chain | 关键链 | Resource-constrained critical path |
| Activity | 活动 | Smallest unit of work |
| PDM | 前导图法 | Precedence Diagramming Method |
| AOA | 箭线图 | Activities on arrows |
| AON | 节点图 | Activities on nodes |
| Forward Pass | 正推法 | Calculate early dates |
| Backward Pass | 逆推法 | Calculate late dates |
| Total Float | 总浮动 | LS - ES or LF - EF |
| Free Float | 自由浮动 | ES(next) - EF(current) - 1 |

---

*Source: Chapter4-Time management.pdf (102 pages) / 来源：第4章-时间管理.pdf*
