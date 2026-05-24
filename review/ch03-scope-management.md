---
chapter: 3
title: "Scope Management / 项目范围管理"
source: "Chapter3-Scope management.pdf"
pages: 93
tags: [scope, requirements, WBS, scope-verification, scope-control, decomposition, MoSCoW]
---

# Chapter 3: Scope Management / 项目范围管理

## 3.1 Overview / 概述

**Definition / 定义:**
- Includes the processes to ensure the project includes **all the work required, and only the work required**, to complete successfully.
- 包括确保项目包含**所有需要的工作且仅包含需要的工作**以成功完成的过程。

**Two Types of Scope / 两种范围:**
- **Product Scope** (产品范围): Features and functions of the product/service
- **Project Scope** (项目范围): Work needed to deliver the product/service

**Processes (6 total) / 六个过程:**
1. **Plan Scope Management** (规划范围管理) — Planning
2. **Collect Requirements** (收集需求) — Planning
3. **Define Scope** (定义范围) — Planning
4. **Create WBS** (创建WBS) — Planning
5. **Validate Scope** (确认范围) — M&C
6. **Control Scope** (控制范围) — M&C

## 3.2 Plan Scope Management / 规划范围管理

**Purpose / 目的:**
- Create a scope management plan and a requirements management plan
- 创建范围管理计划和需求管理计划

**Outputs / 输出:**
- **Scope Management Plan** (范围管理计划): How to define, develop, monitor, control, and verify scope
- **Requirements Management Plan** (需求管理计划): How to collect, analyze, document, and manage requirements

## 3.3 Collect Requirements / 收集需求

**Purpose / 目的:**
- Determine, document, and manage stakeholder needs and requirements
- 确定、记录和管理干系人的需求

**Tools & Techniques / 工具与技术:**
1. **Interviews** (访谈): One-on-one or group discussions
2. **Focus Groups** (焦点小组): Pre-qualified stakeholders discuss
3. **Facilitated Workshops** (引导式研讨会): Cross-functional stakeholders
4. **Group Creativity Techniques** (群体创新技术):
   - **Brainstorming** (头脑风暴)
   - **Nominal Group Technique** (名义小组技术): Rank ideas by voting
   - **Delphi Technique** (德尔菲技术): Anonymous expert consensus
   - **Idea/Mind Mapping** (思维导图)
   - **Affinity Diagram** (亲和图): Group ideas by category
5. **Group Decision-Making** (群体决策):
   - **Unanimity** (一致同意)
   - **Majority** (多数原则)
   - **Plurality** (相对多数)
   - **Dictatorship** (独裁)
6. **Questionnaires and Surveys** (问卷调查)
7. **Observations** (观察): Job shadowing
8. **Prototypes** (原型法): Working model of expected product
9. **Benchmarking** (标杆对照): Compare with other organizations
10. **Context Diagrams** (上下文图): Scope modeling
11. **Document Analysis** (文件分析)

**MoSCoW Method / MoSCoW方法:**
- **M** - Must Have (必须有)
- **S** - Should Have (应该有)
- **C** - Could Have (可以有)
- **W** - Won't Have (不会有)

**Outputs / 输出:**
- **Requirements Documentation** (需求文件)
- **Requirements Traceability Matrix** (需求跟踪矩阵)

**Requirements Documentation Contents / 需求文件内容:**
- Business requirements (业务需求)
- Stakeholder requirements (干系人需求)
- Solution requirements (解决方案需求)
  - Functional requirements (功能需求)
  - Non-functional requirements (非功能需求)
- Transition requirements (过渡需求)
- Project requirements (项目需求)
- Quality requirements (质量需求)

**Requirements Traceability Matrix / 需求跟踪矩阵:**
- Links requirements to their origin (将需求与来源联系)
- Traces requirements throughout the project lifecycle (贯穿项目生命周期跟踪需求)
- Attributes: ID, description, source, priority, status, owner

## 3.4 Define Scope / 定义范围

**Purpose / 目的:**
- Develop a detailed project scope description (制定详细的项目范围描述)
- Define what is and is NOT included in the project (定义项目包含和不包含的内容)

**Tools & Techniques / 工具与技术:**
- Expert judgment (专家判断)
- Data analysis (数据分析): Alternatives analysis
- Decision making (决策): Multicriteria decision analysis
- Product analysis (产品分析): For products that are not tangible
- Interpersonal skills (人际关系技能): Facilitation

**Outputs / 输出:**
- **Project Scope Statement** (项目范围说明书)

**Project Scope Statement Contents / 项目范围说明书内容:**
- Scope description (范围描述)
- Acceptance criteria (验收标准)
- Deliverables (可交付成果)
- Project exclusions (项目除外责任)
- Assumptions (假设)
- Constraints (制约因素)

## 3.5 Create WBS / 创建WBS ★★★

**Purpose / 目的:**
- Subdivide project deliverables and work into smaller, manageable components
- 将项目可交付成果和工作细分为更小、更易管理的组件

**WBS Structure / WBS结构:**
- **Hierarchical** (层级式): Organized by phases or deliverables
- **100% Rule** (100%规则): WBS includes ALL project work
- Each level = increasing detail (每层 = 更多细节)
- **Lowest level = Work Packages** (最底层 = 工作包)

**WBS Dictionary / WBS词典:**
- Provides detailed information about each WBS element
- 提供每个WBS元素的详细信息
- Contents: Code identifier, description, assumptions, milestones, schedule, budget, quality requirements, acceptance criteria, responsible person

**Key Concepts / 关键概念:**
- **Work Package** (工作包): Lowest level, can be estimated for cost and duration
- **Planning Package** (控制账户): Above work package, control point
- **Decomposition** (分解): Breaking down into smaller components
- **Activity** (活动): Further decomposition of work packages for scheduling

**WBS Example / WBS示例:**
```
Project: Website Development
├── 1.0 Planning
│   ├── 1.1 Requirements Gathering
│   ├── 1.2 Project Plan
│   └── 1.3 Stakeholder Approval
├── 2.0 Design
│   ├── 2.1 UI Design
│   ├── 2.2 Database Design
│   └── 2.3 Architecture Design
├── 3.0 Development
│   ├── 3.1 Frontend Development
│   ├── 3.2 Backend Development
│   └── 3.3 Database Implementation
├── 4.0 Testing
│   ├── 4.1 Unit Testing
│   ├── 4.2 Integration Testing
│   └── 4.3 User Acceptance Testing
└── 5.0 Deployment
    ├── 5.1 Deployment Planning
    ├── 5.2 Go-Live
    └── 5.3 Post-Implementation Review
```

**WBS Dictionary Example / WBS词典示例:**
| Field | Content |
|-------|---------|
| WBS Code | 3.2 |
| Title | Backend Development |
| Description | Develop server-side logic, APIs, and database integration |
| Responsible | Development Team Lead |
| Budget | $15,000 |
| Duration | 4 weeks |
| Dependencies | 2.3 Architecture Design |
| Acceptance Criteria | All APIs functional per specification |

## 3.6 Validate Scope / 确认范围 ★★★

**Purpose / 目的:**
- **Formal acceptance** of completed deliverables (正式验收已完成的可交付成果)
- Increases transparency and ensures customer acceptance (增加透明度，确保客户接受)
- Should be done **after Quality Control** (应在质量控制之后进行)

**Key Distinction / 关键区别:**
| Aspect | Validate Scope (确认范围) | Quality Control (质量控制) |
|--------|--------------------------|--------------------------|
| Focus | Acceptance / 验收 | Correctness / 正确性 |
| Who | Customer/Sponsor / 客户/发起人 | QC Team / 质量控制团队 |
| When | After QC / QC之后 | During execution / 执行过程中 |
| Purpose | Formal sign-off / 正式签字 | Verify requirements met / 验证满足需求 |

**Process / 过程:**
1. Review deliverables (审查可交付成果)
2. Compare against acceptance criteria (与验收标准比较)
3. Customer reviews (客户审查)
4. Accept or reject (接受或拒绝)
5. If accepted → formal sign-off (如果接受→正式签字)
6. If rejected → change request (如果拒绝→变更请求)

**Key Point / 关键点:**
- **Unanimity** (一致同意) — all stakeholders must agree
- **Should be incremental** (应该是增量的) — verify throughout the project
- **Platitudes** (老生常谈): "Verify as you go" — don't wait until the end

## 3.7 Control Scope / 控制范围

**Purpose / 目的:**
- Monitor scope status and manage scope baseline changes (监控范围状态，管理范围基准变更)
- Prevent **scope creep** (防止范围蔓延)

**Scope Creep / 范围蔓延:**
- **Definition:** Uncontrolled expansion of scope without adjustments to time, cost, and resources
- **定义：** 不受控制的范围扩展，未调整时间、成本和资源
- **Cause:** Poor scope definition, lack of change control
- **Cause:** 范围定义不清，缺乏变更控制
- **Gold Plating** (镀金): Adding extra features not in the requirements (添加需求之外的功能)

**Tools & Techniques / 工具与技术:**
- Variance analysis (偏差分析)
- Trend analysis (趋势分析)
- Compare actual vs baseline (比较实际与基准)

**Key Prevention Methods / 关键预防方法:**
1. Clear scope statement (清晰的范围说明书)
2. Well-defined requirements (明确的需求)
3. Formal change control process (正式变更控制流程)
4. Stakeholder sign-off (干系人签字确认)
5. Scope baseline (范围基准)

## 3.8 Requirements Collection Techniques Comparison / 需求收集技术对比

| Technique | Best For | Pros | Cons |
|-----------|----------|------|------|
| **Interviews** | Detailed requirements | In-depth | Time-consuming |
| **Focus Groups** | Diverse perspectives | Group dynamics | Groupthink risk |
| **Workshops** | Cross-functional requirements | Fast consensus | Requires skilled facilitator |
| **Brainstorming** | Creative solutions | Many ideas | Hard to evaluate |
| **Delphi Technique** | Expert consensus | Anonymous, unbiased | Slow |
| **Nominal Group** | Prioritization | Equal participation | Limited to small groups |
| **Questionnaires** | Large groups | Quick, wide reach | Superficial |
| **Observations** | Actual work processes | Real-world view | Hawthorne effect |
| **Prototypes** | Visual requirements | Tangible feedback | May limit creativity |
| **Benchmarking** | Best practices | Proven standards | May not fit context |
| **Document Analysis** | Existing requirements | Available data | May be outdated |
| **Affinity Diagram** | Organizing ideas | Visual grouping | Subjective categorization |

## 3.9 Stakeholder Analysis in Requirements / 需求中的干系人分析

**Stakeholder Categories / 干系人类别:**
1. **Ignorables** (可忽略的): Low power, low interest — monitor only
2. **Complacents** (自满的): Low power, high interest — keep informed
3. **Show Stoppers** (关键的): High power, low interest — keep satisfied
4. **Problem Children** (问题人物): High power, high interest — manage closely

**Stakeholder Power Grid / 干系人权力网格:**
```
          Low Power          High Power
High Interest  [Complacents]    [Problem Children]
Low Interest   [Ignorables]     [Show Stoppers]
```

**Engagement Levels / 参与级别:**
- **Unaware** (不知晓): Don't know about project
- **Resistant** (抵制): Know but resist change
- **Neutral** (中立): Neither supportive nor resistant
- **Leading** (领导): Actively engaged in ensuring success

## 3.10 Key Terms / 关键术语

| English | Chinese | Definition |
|---------|---------|------------|
| Scope | 范围 | All the work required |
| Product Scope | 产品范围 | Features and functions |
| Project Scope | 项目范围 | Work to deliver product |
| WBS | 工作分解结构 | Hierarchical decomposition |
| Work Package | 工作包 | Lowest level of WBS |
| WBS Dictionary | WBS词典 | Details for each WBS element |
| Scope Creep | 范围蔓延 | Uncontrolled scope expansion |
| Gold Plating | 镀金 | Adding extra features |
| Decomposition | 分解 | Breaking into smaller parts |
| Requirements Traceability Matrix | 需求跟踪矩阵 | Links requirements to sources |
| Validate Scope | 确认范围 | Formal acceptance of deliverables |
| Scope Baseline | 范围基准 | Approved scope + WBS + WBS Dictionary |
| MoSCoW | MoSCoW方法 | Must/Should/Could/Won't prioritization |
| Delphi Technique | 德尔菲技术 | Anonymous expert consensus |
| 100% Rule | 100%规则 | WBS must include all work |

## 3.11 Scope Management Checklist / 范围管理检查清单

- [ ] Scope management plan created (范围管理计划已创建)
- [ ] Requirements collected using multiple techniques (使用多种技术收集需求)
- [ ] Requirements documented and traceable (需求已记录并可跟踪)
- [ ] Scope statement defines boundaries (范围说明书定义了边界)
- [ ] WBS created with 100% rule (WBS已创建并符合100%规则)
- [ ] WBS dictionary completed (WBS词典已完成)
- [ ] Scope baseline approved (范围基准已批准)
- [ ] Validate scope process defined (确认范围过程已定义)
- [ ] Change control process in place (变更控制流程已到位)
- [ ] Scope monitoring ongoing (范围监控持续进行)

---

*Source: Chapter3-Scope management.pdf (93 pages) / 来源：第3章-范围管理.pdf*
