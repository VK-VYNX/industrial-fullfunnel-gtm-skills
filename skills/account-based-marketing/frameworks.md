# ABM Frameworks

## Framework 1: The Full-Funnel ABM Model

ABM is not a top-of-funnel activity. It spans the entire revenue lifecycle:

```mermaid
flowchart LR
    A[Create Awareness] --> B[Generate Demand]
    B --> C[Capture Demand]
    C --> D[Activate]
    D --> E[Onboard]
    E --> F[Retain & Upsell]
    
    style A fill:#e1f5fe
    style B fill:#b3e5fc
    style C fill:#81d4fa
    style D fill:#4fc3f7
    style E fill:#29b6f6
    style F fill:#039be5
```

Each stage has distinct goals, content types, channels, and metrics. The failure mode for most ABM programs is treating this as a linear funnel rather than a continuous, overlapping set of activities that must run concurrently.

**Key insight:** In enterprise B2B, 86% of buyers shortlist a vendor they discovered BEFORE they started a buying process. This means awareness creation is not optional — it is the single highest-leverage activity you can invest in.

## Framework 2: The 3-Tier Account Segmentation Model

```mermaid
flowchart TD
    ALL[All ICP Accounts] --> T1[Tier 1: 1:1]
    ALL --> T2[Tier 2: 1:Few]
    ALL --> T3[Tier 3: 1:Many]
    
    T1 --> T1D["Fully personalized
    Dedicated content
    1:1 sales engagement
    Custom playbooks
    ACV $100K+"]
    
    T2 --> T2D["Cluster-personalized
    Shared content by cluster
    1:few sales engagement
    Cluster playbooks
    ACV $50K+"]
    
    T3 --> T3D["Scaled programs
    Segment-level content
    Automated engagement
    Demand gen programs
    Any ACV"]
```

**Tier assignment criteria:**

| Tier | Personalization | Account Count | Resource Intensity | Typical ACV |
|---|---|---|---|---|
| Tier 1 (1:1) | Fully personalized per account | 5-20 accounts | Very high — dedicated team | $100K+ |
| Tier 2 (1:Few) | Personalized per cluster | 50-200 accounts | Moderate — shared resources | $50K+ |
| Tier 3 (1:Many) | Segment-level personalization | 200+ accounts | Low — automated | Any |

**Critical rule:** Only assign Tier 1 and Tier 2 to accounts with ACV of $50K+ to justify ROI of personalized engagement.

## Framework 3: The 3-List Prioritization Model

This is the operational prioritization that sits on top of the 3-Tier model. It groups accounts by likelihood of creating a sales opportunity THIS QUARTER:

```mermaid
flowchart TD
    SEG{Account Segmentation} --> CLUSTER
    SEG --> FUTURE
    SEG --> ACTIVE
    
    CLUSTER["CLUSTER ICP
    ─────────────
    Vendor unaware
    Product need unknown
    Opportunity likelihood: <5%
    ─────────────
    ACTION: Cluster demand gen
    & brand awareness program
    ─────────────
    EXIT: Hit engagement
    threshold → Future Pipeline"] 
    
    FUTURE["FUTURE PIPELINE
    ─────────────
    Vendor aware
    Product need unknown
    Opportunity likelihood: <30%
    ─────────────
    ACTION: Research, map & engage
    buying committee. 5-10 accounts
    per SDR per week.
    ─────────────
    EXIT: Product need evidence
    detected → Active Focus"]
    
    ACTIVE["ACTIVE FOCUS
    ─────────────
    Vendor aware
    Product need evidence strong
    Opportunity likelihood: >30%
    ─────────────
    ACTION: Fully personalized
    engagement. 1:1 content,
    custom playbooks.
    ─────────────
    EXIT: Sales opportunity
    created OR account stalls
    OR disqualified"]
    
    CLUSTER -->|Engagement threshold reached| FUTURE
    FUTURE -->|Product need evidence detected| ACTIVE
    ACTIVE -->|Opportunity created| WON[Sales Opportunity]
    ACTIVE -->|Account disengages| CLUSTER
```

**Why this replaces account scoring:** Account scores track 1st-party interactions and 3rd-party signals but ignore relationship, vendor awareness, and product need evidence. A high score does not mean the account is sales-ready. The 3-List model forces explicit categorization based on the three factors that actually determine opportunity likelihood.

## Framework 4: The 8 Pillars of ABM Strategy

```mermaid
flowchart TD
    P1[1. Goals & Objectives] --> P2[2. ICP Definition]
    P2 --> P3[3. Account List Building]
    P3 --> P4[4. Account Research & Enrichment]
    P4 --> P5[5. ABM Playbooks]
    P5 --> P6[6. Team Structure & Roles]
    P6 --> P7[7. Technology Stack]
    P7 --> P8[8. Metrics & Reporting]
    
    P1 --- P8
    P5 --- P6
    P5 --- P7
```

| Pillar | Definition | Key Questions |
|---|---|---|
| 1. Goals & Objectives | What business outcome ABM must deliver | Which of the 4 ABM goals apply? What is the target pipeline number? What timeline? |
| 2. ICP Definition | Which companies you target and why | What are the 5 pillars of your ICP? What disqualifies a company? |
| 3. Account List Building | Where you find target accounts | Intent data, social engagement, events, network — what are your sources? |
| 4. Research & Enrichment | What you know about each account | Buying committee mapped? Initiatives identified? Challenges understood? |
| 5. ABM Playbooks | What you do to engage each account | Warm-up, development, and activation plays defined? Sequenced by buyer journey? |
| 6. Team & Roles | Who executes | Core team defined? Marketing and sales roles clear? SDR capacity planned? |
| 7. Technology | What tools enable execution | CRM, intent data, content delivery, engagement tracking — what is needed vs. nice-to-have? |
| 8. Metrics | How you measure success | Leading and lagging indicators defined? Weekly review cadence set? |

## Framework 5: The 4 ABM Goal Types

```mermaid
flowchart LR
    NETNEW[Net-New Pipeline] --> ACCEL[Pipeline Acceleration]
    ACCEL --> EXPAND[Expansion & Upsell]
    EXPAND --> RENEW[Renewals]
```

| Goal | Content Role | Primary Metric | Typical Playbook |
|---|---|---|---|
| **Net-New Pipeline** | Create awareness, demonstrate relevance, equip sales | Marketing-sourced pipeline, account-to-pipeline rate | Warm-up → Development → Activation |
| **Pipeline Acceleration** | Help champions sell internally, answer objections, prove ROI | Win rate, sales cycle length, deal size | Buyer enablement, business cases, reference stories |
| **Expansion & Upsell** | Showcase new use cases, prove evolving value, reduce switching cost | Net revenue retention, expansion revenue | Usage reviews, new feature education, QBRs |
| **Renewals** | Demonstrate ongoing value, prevent competitive displacement | Renewal rate, churn rate | Value realization reports, stakeholder health checks |

## Framework 6: The 7-Stage Buyer Journey

```mermaid
flowchart LR
    S1[1. Awareness] --> S2[2. Category Consideration]
    S2 --> S3[3. Solution Evaluation]
    S3 --> S4[4. Vendor Vetting]
    S4 --> S5[5. Decision & Purchase]
    S5 --> S6[6. Implementation]
    S6 --> S7[7. Expansion & Advocacy]
```

| Stage | Buyer Mindset | Your Role | Content Type |
|---|---|---|---|
| 1. Awareness | "I have a challenge/opportunity" | Help them name the problem | Thought leadership, research, industry trends |
| 2. Category Consideration | "What approaches exist to solve this?" | Educate on approaches, not products | Frameworks, comparison guides, methodology content |
| 3. Solution Evaluation | "Which specific solutions fit my needs?" | Differentiate your approach | Case studies, demos, technical deep-dives |
| 4. Vendor Vetting | "Which vendor should I shortlist?" | Prove you are the right choice | ROI calculators, references, proof of concepts |
| 5. Decision & Purchase | "How do I get internal consensus?" | Arm the champion | Business case templates, TCO analysis, objection handlers |
| 6. Implementation | "How do I make this work?" | Ensure time-to-value | Onboarding guides, playbooks, training |
| 7. Expansion & Advocacy | "What else can this do for us?" | Discover new use cases | Usage reviews, new feature education, advocacy programs |

**Key insight:** 97% of your target market is NOT in a buying mode at any given time. ABM's primary job is to nurture the 97% so that when they do enter a buying process, you are already on their shortlist.

## Framework 7: 3 Types of Intent

```mermaid
flowchart TD
    INTENT[Intent Signals] --> LEARNING[Learning Intent]
    INTENT --> SOLUTION[Solution Intent]
    INTENT --> VENDOR[Vendor Intent]
    
    LEARNING --> LE["'I want to be better at my job'
    Buying intent: LOW
    Action: Nurturing content, 
    build audience, stay visible"]
    
    SOLUTION --> SO["'We need to solve a problem'
    Buying intent: MEDIUM
    Action: Educate on approaches,
    differentiate your solution,
    multi-thread"]
    
    VENDOR --> VE["'We want a solution like yours'
    Buying intent: HIGH
    Action: Enable evaluation,
    provide proof, arm champion,
    facilitate consensus"]
```

**Critical rule:** Never treat every signal as buying intent. A content download is learning intent. A pricing page visit is vendor intent. They require completely different responses.

## Framework 8: The Full-Funnel Measurement Model

```mermaid
flowchart LR
    LEADING[Leading Indicators] --> LAGGING[Lagging Indicators]
    
    LEADING --> LI["Account engagement
    Conversations started
    Buying committee mapped
    Content consumed
    Meeting acceptance rate"]
    
    LAGGING --> LA["Pipeline generated
    Opportunities created
    Win rate
    Deal size (ACV)
    Revenue closed"]
```

**Rule:** If you only measure lagging indicators, you will always be reactive. Leading indicators tell you whether your program is on track weeks or months before pipeline appears.

## Framework 9: The ABM Pilot Sprint Model

```mermaid
flowchart LR
    PILOT[Pilot: 6-12 weeks] --> OPS[Operationalize: 1 quarter]
    OPS --> SCALE[Scale: ongoing]
    
    PILOT --> PD["Scope: 20-50 accounts
    1 cluster, 1 geo, 1 persona
    1 small cross-functional team
    Prove the model works"]
    
    OPS --> OD["Scope: Expand to all clusters
    Add team members
    Build repeatable playbooks
    Establish weekly cadence"]
    
    SCALE --> SD["Scope: Full program
    Multiple teams
    Automated where possible
    Continuous optimization"]
```

**11 steps from pilot to scale:**
1. Problem buy-in — leadership and team must acknowledge the problem
2. Solution buy-in — define what to fix, prepare pilot project memo
3. Scope down — 1 cluster, 1 geo, 1 persona, 1 team, 10-20 accounts
4. Create pilot playbook — make current programs account-based, do not start from scratch
5. Include — Account Selection, Prioritization, Research, Awareness, Development, Activation
6. Break down success metrics into leading indicators within 30/60/90-day timeline
7. Schedule weekly meetings — wins, KPIs, bottlenecks, account insights
8. Execute the pilot and make success visible
9. Run pilot retrospective
10. Operationalize — standardize, document, train
11. Scale — expand accounts, clusters, team
