# ABM Strategy Development — The 8 Pillars

## Overview

The 8 Pillars of ABM Strategy is the complete framework for building an ABM program from scratch. Each pillar depends on the previous ones — you cannot skip pillars.

```mermaid
flowchart TD
    P1["Pillar 1: Goals & Objectives"] --> P2["Pillar 2: ICP Definition"]
    P2 --> P3["Pillar 3: Account List Building"]
    P3 --> P4["Pillar 4: Account Research & Enrichment"]
    P4 --> P5["Pillar 5: ABM Playbooks"]
    P5 --> P6["Pillar 6: Team Structure & Roles"]
    P6 --> P7["Pillar 7: Technology Stack"]
    P7 --> P8["Pillar 8: Metrics & Reporting"]
    
    P8 -.->|Feedback loop| P1
    P5 -.->|Refines| P3
```

## Pillar 1: Goals & Objectives

### Define the primary ABM goal

Select from the 4 ABM goal types (see `databases/abm-goals.md`):

1. Net-New Pipeline
2. Pipeline Acceleration
3. Expansion & Upsell
4. Renewals

### Set target metrics with 3 scenarios

Define three scenarios for your primary metric:

| Scenario | Pipeline Target | Assumptions |
|---|---|---|
| Conservative | [X] | 70% of account-to-pipeline rate, current ACV, current win rate |
| Target | [Y] | 85% of account-to-pipeline rate, 1.2x ACV, current win rate |
| Stretch | [Z] | 100% of account-to-pipeline rate, 1.5x ACV, 1.2x win rate |

### Calculate sales pipeline velocity

```
Pipeline Velocity = (# of Open Opportunities) × (Close Rate) × (ACV) / (Sales Cycle Length in months)
```

**Example:**
- Open opportunities: 40
- Close rate: 21%
- ACV: $100,000
- Sales cycle: 8 months
- Pipeline velocity = 40 × 0.21 × $100,000 / 8 = $105,000/month

This baseline tells you how much pipeline your current motion generates and what ABM must improve.

### Define goals with leadership

Present the pilot project memo with:
1. Current state (pipeline velocity, close rates, ACV)
2. Problem statement (what is not working)
3. Proposed ABM approach (which goal, which accounts, which playbook)
4. Expected outcomes (3 scenarios)
5. Resource requirements (team, budget, time)
6. Risk mitigation (what could go wrong and how you address it)

## Pillar 2: ICP Definition

See `databases/icp.md` for the complete ICP framework. At the strategy level, the key actions are:

1. **Analyze your best customers** — top 20% by revenue and satisfaction
2. **Identify firmographic patterns** — industry, revenue, geography, growth rate
3. **Map buying committees** — who influences and decides
4. **Define qualification AND disqualification criteria**
5. **Validate with sales** — do these match the deals they win most?

**Common mistake:** Defining an ICP that is too broad ("mid-market companies in North America"). The narrower the ICP, the more effective ABM becomes. A well-defined ICP disqualifies more companies than it qualifies.

## Pillar 3: Account List Building

See `account-list-building.md` for the full process. At the strategy level:

### 4 Sources of Target Accounts

```mermaid
flowchart LR
    S1[Intent Data] --> LIST[Target Account List]
    S2[Social Engagement] --> LIST
    S3[Events & Communities] --> LIST
    S4[Network & Referrals] --> LIST
    
    LIST --> SEG[Segment by Tier]
    LIST --> PRIO[Prioritize by List]
```

| Source | What It Captures | When to Use |
|---|---|---|
| Intent data platforms (6sense, Bombora, Demandbase) | Companies researching topics related to your solution | When budget allows ($2K-10K/month). Best for identifying early-stage interest. |
| Social engagement (LinkedIn) | People engaging with your content, competitors' content, or relevant topics | Always. Free to start, most direct signal of awareness. |
| Events & communities | Attendees of industry events, members of professional communities | When you have event presence or community access. |
| Network & referrals | Introductions from existing customers, partners, industry contacts | Highest conversion source. Always prioritize warm intros. |

### Account list sizing

| Program Stage | Account Count | Breakdown |
|---|---|---|
| Pilot | 20-50 | 5-10 Tier 1, 15-25 Tier 2, 10-15 Tier 3 |
| Operationalized | 100-300 | 10-20 Tier 1, 50-150 Tier 2, 50-150 Tier 3 |
| Scaled | 500+ | 20-50 Tier 1, 200+ Tier 2, 300+ Tier 3 |

## Pillar 4: Account Research & Enrichment

See `account-research.md` for the full process. At the strategy level:

### Research Depth by Tier

| Research Element | Tier 1 | Tier 2 | Tier 3 |
|---|---|---|---|
| Firmographic data | Full | Full | Basic |
| Buying committee mapped | All roles | 2-3 key roles | Decision maker only |
| Key initiatives | Documented from conversations | Identified from public sources | Not required |
| Challenges | Per role, from interviews | Cluster-level assumptions | Segment-level assumptions |
| Content engagement | Per person, per asset | Per account | Aggregate |

### Research Sources

| Source | Tier 1 | Tier 2 | Tier 3 |
|---|---|---|---|
| LinkedIn profiles | Yes | Yes | No |
| Company website & press releases | Yes | Yes | No |
| Job postings | Yes | No | No |
| Industry reports | Yes | Yes | No |
| Customer/advisor interviews | Yes | No | No |
| Intent data | Yes | Yes | Yes |
| Direct outreach (informational) | Yes | Selected | No |

## Pillar 5: ABM Playbooks

This is the execution engine. See `warm-up-playbook.md` and `activation-playbook.md` for full details. At the strategy level:

### Playbook Architecture

```mermaid
flowchart TD
    PLAY[ABM Playbook] --> PHASE1[Warm-Up Phase]
    PLAY --> PHASE2[Development Phase]
    PLAY --> PHASE3[Activation Phase]
    
    PHASE1 --> P1D["Goal: Create awareness
    Duration: 2-8 weeks
    Activities: Thought leadership, events,
    market research, social engagement
    Exit: Account engages with content"]
    
    PHASE2 --> P2D["Goal: Build relationship, confirm need
    Duration: 4-12 weeks
    Activities: Personalized outreach,
    buying committee mapping, content sharing
    Exit: Product need evidence confirmed"]
    
    PHASE3 --> P3D["Goal: Create sales opportunity
    Duration: 2-6 weeks
    Activities: 1:1 content hubs,
    business case support, discovery calls
    Exit: Sales opportunity created"]
```

### Playbook Selection by Account Status

| Account Status | Playbook | Key Activities |
|---|---|---|
| Cluster ICP (unaware) | Cluster Demand Gen | Thought leadership, events, market research |
| Future Pipeline (aware, need unknown) | Account Development | Research, personalized outreach, buying committee engagement |
| Active Focus (need confirmed) | Account Activation | 1:1 content, business cases, discovery calls, references |

### Three Types of Playbooks by Temporal Nature

| Type | Description | Example |
|---|---|---|
| **Always-on** | Continuous execution, runs indefinitely | Thought leadership nurturing, social engagement, 3rd-party signal tracking |
| **Program-based** | Planned initiatives with start/end dates | Month 1: Content collaborations, Month 2: Webinar, Month 3: Follow-up workshops |
| **Signal-based** | Reactive execution triggered by detected signals | Intent spike detected → accelerated outreach cadence |

**Rule:** Every ABM program needs all three types. Relying on only one type (typically always-on) leaves gaps.

## Pillar 6: Team Structure & Roles

### Minimum Viable Team

```mermaid
flowchart TD
    TEAM[ABM Pilot Team] --> CORE[Core Team]
    TEAM --> SUPPORT[Supporting Team]
    
    CORE --> C1[ABM Lead / Strategist]
    CORE --> C2[SDR / Inside Sales]
    
    SUPPORT --> S1[Account Executive]
    SUPPORT --> S2[Subject Matter Expert]
    SUPPORT --> S3[Content Marketer]
    SUPPORT --> S4[RevOps / Analytics]
    
    C1 --> C1D["Owns strategy, account selection,
    playbook design, content coordination,
    reporting. Reports to both marketing
    and sales leadership."]
    
    C2 --> C2D["Owns outreach execution,
    buying committee research,
    meeting booking, signal logging.
    5-10 accounts per SDR per week
    for Future Pipeline accounts."]
```

### Team Expansion as Program Scales

| Stage | Core Team | Supporting Team | Account Load |
|---|---|---|---|
| Pilot | 1 ABM Lead + 1 SDR | 1 AE (part-time) + 1 Content (part-time) | 20-50 accounts |
| Operationalized | 1 ABM Lead + 2-3 SDRs | 2 AEs + 1 Content + 1 RevOps | 100-300 accounts |
| Scaled | 1 ABM Director + 4-6 SDRs | 4+ AEs + 2 Content + 1 RevOps + 1 Expansion | 500+ accounts |

## Pillar 7: Technology Stack

### Tech Stack by Maturity

| Category | Pilot (Minimum) | Operationalized | Scaled |
|---|---|---|---|
| CRM | Salesforce/HubSpot (existing) | Same + custom objects | Same + ABM-specific fields and automation |
| Intent Data | None (rely on social signals) | 1 platform (6sense/Bombora/Demandbase) | Multiple intent sources |
| Content Delivery | Email + LinkedIn + Google Drive | Paperflite/Docsend for tracking | Personalized content hubs per account |
| Engagement Tracking | Manual spreadsheet | CRM activity logging | Automated engagement scoring |
| Ads | LinkedIn organic only | LinkedIn Ads + retargeting | Multi-platform ABM advertising |
| Social | LinkedIn personal profiles | Company + personal + scheduling tool | Full social management platform |

**Rule:** Do not wait for the perfect tech stack. Start with what you have. Add tools only when you can clearly articulate what gap they fill.

## Pillar 8: Metrics & Reporting

See `metrics-and-reporting.md` for the complete framework. At the strategy level:

### Leading vs. Lagging Indicators

| Type | Metric | Why It Matters |
|---|---|---|
| Leading | Account engagement rate | Are accounts interacting with our content? |
| Leading | Conversations started | Are we getting responses to outreach? |
| Leading | Buying committee members engaged | Are we multi-threading effectively? |
| Leading | Content consumed per account | Is our content resonating with the right people? |
| Leading | Meeting acceptance rate | Is our outreach effective? |
| Lagging | Pipeline generated ($ amount) | Is the program creating revenue potential? |
| Lagging | Opportunities created (count) | Are engaged accounts converting to pipeline? |
| Lagging | Win rate | Are we winning the deals we create? |
| Lagging | Average deal size (ACV) | Are ABM deals larger than non-ABM deals? |
| Lagging | Sales cycle length | Are ABM deals closing faster? |

### Reporting Cadence

| Frequency | Report | Audience |
|---|---|---|
| Weekly | Account-level engagement and activity review | ABM team |
| Bi-weekly | Cluster-level performance and pipeline update | ABM team + sales leadership |
| Monthly | Program-level metrics vs. targets | Marketing + sales leadership |
| Quarterly | Business impact review (pipeline, revenue, ROI) | Executive team |
