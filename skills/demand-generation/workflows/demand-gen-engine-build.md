# 3-Pillar Demand Gen Engine Build

## Overview

The demand gen engine is built on three pillars: **Awareness & Demand Gen**, **Content Distribution**, and **Demand Capture**. Each pillar reinforces the others, creating a compound effect that accelerates over time.

```mermaid
flowchart LR
    subgraph P1[Pillar 1: Awareness & Demand Gen]
        A1[Define ICP & Target Accounts]
        A2[Map Buyer Journey]
        A3[Identify Content Needs]
        A4[Build Content Engine]
    end

    subgraph P2[Pillar 2: Content Distribution]
        B1[Organic Channels]
        B2[Paid Channels]
        B3[1:1 Outreach]
        B4[Partners & Communities]
    end

    subgraph P3[Pillar 3: Demand Capture]
        C1[Inbound Capture]
        C2[Allbound Capture]
        C3[ABM Sequences]
    end

    P1 --> P2 --> P3
    C3 -.->|feedback loop|A1
```

## Step-by-Step Process

### Step 1: Define ICP and Target Accounts

```mermaid
flowchart TD
    A[Analyze best existing customers] --> B[Identify firmographic patterns]
    B --> C[Identify technographic patterns]
    C --> D[Identify psychographic signals]
    D --> E[Build ICP scorecard]
    E --> F[Generate target account list]
    F --> G[Tier accounts: Tier 1 / Tier 2 / Tier 3]
```

- **Firmographics**: Industry, revenue, employee count, geography
- **Technographics**: Current tech stack, integration needs, migration signals
- **Psychographics**: Strategic initiatives, pain patterns, buying behavior
- **Tiering**: Tier 1 (high-fit, high-intent), Tier 2 (high-fit), Tier 3 (partial fit)

### Step 2: Map the Buyer Journey (7 Stages)

```mermaid
flowchart LR
    S1[1. Unaware] --> S2[2. Problem Aware]
    S2 --> S3[3. Solution Aware]
    S3 --> S4[4. Vendor Aware]
    S4 --> S5[5. Active Evaluation]
    S5 --> S6[6. Commitment]
    S6 --> S7[7. Purchase & Expansion]
```

| Stage | Buyer Mindset | Content Need |
|-------|--------------|-------------|
| 1. Unaware | "Everything is fine" | Provocative thought leadership |
| 2. Problem Aware | "I have a problem but don't know the solution" | Educational content on the problem space |
| 3. Solution Aware | "I know solutions exist but haven't picked one" | Comparison, framework, methodology content |
| 4. Vendor Aware | "I know who the players are" | Differentiated POV, case studies, proof |
| 5. Active Evaluation | "I'm comparing vendors" | ROI calculators, demos, technical deep-dives |
| 6. Commitment | "I want to buy" | Business case support, TCO, implementation plan |
| 7. Purchase & Expansion | "I've bought, now what?" | Onboarding, success stories, expansion content |

### Step 3: Identify Content Needs Per Stage

```mermaid
flowchart TD
    A[For each buyer journey stage] --> B[For each buying committee role]
    B --> C[List questions the role asks]
    C --> D[Map content formats that answer those questions]
    D --> E[Prioritize by impact on pipeline velocity]
```

### Step 4: Build Content Creation Engine

```mermaid
flowchart LR
    A[Expert provides opinion<br/>and key talking points] --> B[Writing studio drafts<br/>from expert input]
    B --> C[Expert reviews<br/>and validates]
    C --> D[Publish on LinkedIn<br/>first]
    D --> E{Validated by<br/>engagement?}
    E -->|Yes| F[Repurpose into<br/>blog post / long-form]
    E -->|No| G[Iterate or discard]
    G --> A
```

**Key principle**: Expert opinion first, writing studio second. Content that starts with expert insight and is validated by LinkedIn engagement before investing in long-form production.

### Step 5: Set Up Distribution Channels

| Channel | Type | Best For |
|---------|------|----------|
| LinkedIn organic | Owned | Thought leadership, awareness |
| Newsletter | Owned | Nurture, deep engagement |
| Blog / SEO | Owned | Inbound capture, evergreen awareness |
| LinkedIn / Google Ads | Paid | Accelerated reach, retargeting |
| Direct outreach | 1:1 | Tier 1 accounts, ABM |
| Partner co-marketing | Borrowed | Expanded reach, credibility transfer |
| Community participation | Earned | Trust building, pipeline signals |

### Step 6: Implement Demand Capture

See `demand-capture.md` for the full workflow.

### Step 7: Measure and Optimize

```mermaid
flowchart TD
    A[Primary Business Metrics] --> A1[Pipeline generated]
    A --> A2[SQLs from target accounts]
    A --> A3[Win rate]
    A --> A4[Revenue attributed to demand gen]

    B[Secondary Marketing Metrics] --> B1[Engagement from target accounts]
    B --> B2[Content consumption by ICP]
    B --> B3[Brand search volume]
    B --> B4[Inbound demo requests]

    C[Optimization Loop] --> C1[Identify leaking stages]
    C --> C2[Test new content / channels]
    C --> C3[Double down on what works]
    C --> C4[Cut what doesn't]
```

## The Compound Effect of Demand Generation

```mermaid
flowchart TD
    A[Consistent demand gen<br/>over 6-12 months] --> B[Leads]
    A --> C[Referrals]
    A --> D[Brand mentions]
    A --> E[Media appearances]
    A --> F[Organic inbound]
    B --> G[Revenue]
    C --> G
    D --> H[Increased trust]
    E --> H
    H --> F
    F --> B
```

Demand generation is not a campaign — it is a system that compounds. Early efforts produce modest results, but over time the accumulated awareness, trust, and content assets create a flywheel:

- **Leads** come from people who have been reading your content for months.
- **Referrals** come from people who trust your brand enough to recommend it.
- **Brand mentions** happen because your POV is known in the market.
- **Media appearances** are earned because journalists and podcast hosts find you through your content.
- **Revenue** compounds because deal velocity increases as trust accumulates.

## Case Study: Postindustria

```mermaid
flowchart LR
    A[3-Pillar Engine<br/>implemented] --> B[9 enterprise qualified<br/>sales opportunities]
    B --> C[3 new contracts<br/>with 10x ACV]
    C --> D[Deals closed after<br/>7-8 months of work]
    A --> E[30% of company<br/>installed engagement tool]
```

| Metric | Result |
|--------|--------|
| Enterprise qualified sales opportunities | 9 |
| New contracts closed | 3 |
| ACV multiplier | 10x |
| Time to close | 7-8 months |
| Internal engagement tool adoption | 30% of company |
| Key insight | Demand gen compounds — the pipeline generated in months 7-8 was built on awareness created in months 1-3 |
