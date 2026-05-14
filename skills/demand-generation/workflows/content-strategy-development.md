# Content Strategy Development — The MOIN Process

## Overview

The **Map of Informational Needs (MOIN)** is the process of systematically identifying every question your buying committee asks at every stage of the buyer journey, then creating content that answers each question better than anyone else.

```mermaid
flowchart TD
    A[Step 1: Map Buying Committee] --> B[Step 2: Identify Questions Per Role Per Stage]
    B --> C[Step 3: Create Content That Answers Each Question]
    C --> D[Step 4: Map Content to Channels]
    D --> E[Step 5: Build Content Calendar]
    E --> F[Publish & Measure]
    F -->|feedback|B
```

## Step 1: Map Buying Committee Roles

```mermaid
flowchart TD
    A[Target Account] --> B[Champion / End User]
    A --> C[Economic Buyer / VP+]
    A --> D[Technical Evaluator]
    A --> E[Legal / Compliance]
    A --> F[Procurement]
    A --> G[Influencers / Peers]
```

For each ICP, document:
- **Role title** and seniority level
- **What they care about** (outcomes, risks, effort)
- **Where they consume information** (LinkedIn, email, communities, events)
- **Who they trust** (peers, analysts, specific publications)
- **Their veto power** in the buying decision

## Step 2: Identify Questions Each Role Asks at Each Buyer Journey Stage

Build a **MOIN Grid**:

```mermaid
flowchart LR
    subgraph Roles
        R1[Champion]
        R2[Economic Buyer]
        R3[Technical Evaluator]
    end

    subgraph Stages
        S1[Problem Aware]
        S2[Solution Aware]
        S3[Active Evaluation]
        S4[Commitment]
    end

    R1 --- S1
    R1 --- S2
    R1 --- S3
    R1 --- S4
    R2 --- S1
    R2 --- S2
    R2 --- S3
    R2 --- S4
    R3 --- S1
    R3 --- S2
    R3 --- S3
    R3 --- S4
```

### Example MOIN Grid Template

| Role | Problem Aware | Solution Aware | Active Evaluation | Commitment |
|------|--------------|----------------|-------------------|------------|
| Champion | "How do I convince my boss this is a priority?" | "Which solution is easiest to implement?" | "Can I see a demo with my data?" | "What does onboarding look like?" |
| Economic Buyer | "Is this problem big enough to fund?" | "What's the ROI?" | "How does this compare on cost?" | "What's the risk of choosing them?" |
| Technical Evaluator | "Does this integrate with our stack?" | "What's the architecture?" | "Can we run a POC?" | "What's the SLA?" |
| Procurement | — | — | "What are the contract terms?" | "Can we get a discount?" |

## Step 3: Create Content That Answers Each Question

```mermaid
flowchart TD
    A[For each cell in the MOIN grid] --> B{Does 3x-5x better<br/>content already exist?}
    B -->|Yes| C[Skip — do not produce<br/>unless you can beat it 3x-5x]
    B -->|No| D[Produce content]
    D --> E[Run through quality checklist]
    E -->|Pass| F[Publish]
    E -->|Fail| G[Revise or discard]
```

## Content Quality Checklist

Every piece of content must pass all five checks before publishing:

| # | Check | Question |
|---|-------|----------|
| 1 | **Relevance** | Is it relevant to the target account's challenges? |
| 2 | **Actionability** | Does it provide actionable insights, not just information? |
| 3 | **Differentiation** | Is it differentiated from what already exists? |
| 4 | **Alignment** | Does it align with our positioning and value proposition? |
| 5 | **Repurposeability** | Can it be repurposed across channels? |

```mermaid
flowchart LR
    A[Relevant?] -->|Yes| B[Actionable?]
    B -->|Yes| C[Differentiated?]
    C -->|Yes| D[Aligned?]
    D -->|Yes| E[Repurposeable?]
    E -->|Yes| F[PUBLISH]
    A -->|No| G[Revise]
    B -->|No| G
    C -->|No| G
    D -->|No| G
    E -->|No| G
```

## The 3x-5x Better Content Rule

**Only produce content if it can be 3x-5x better than what is already ranked #1.**

This rule comes from the Sales Hacker case study: when they committed to producing content that was meaningfully better than the #1 result, their traffic and engagement multiplied. The logic is simple:

- The internet does not need another mediocre blog post on the same topic.
- If you cannot make it 3x-5x better, you will not displace what already exists.
- Resources spent on "me too" content are wasted.

```mermaid
flowchart TD
    A[Topic identified] --> B[Research top 3 results<br/>currently ranking]
    B --> C[Can we produce content<br/>3x-5x better?]
    C -->|Yes| D[Invest in creation]
    C -->|No| E[Pick a different topic<br/>or unique angle]
    D --> F[Create the best resource<br/>on this topic on the internet]
```

**How to make content 3x-5x better:**
- Original data or research instead of recycled statistics
- Expert interviews instead of generic advice
- Interactive elements (calculators, templates) instead of static text
- Deeper technical detail instead of surface-level overviews
- Real case studies with specific numbers instead of vague claims

## Step 4: Map Content to Channels

| Content Type | LinkedIn | Blog | Email | Webinar | Community | Paid |
|-------------|----------|------|-------|---------|-----------|------|
| Thought leadership | ✓ (primary) | ✓ | ✓ | | ✓ | |
| How-to / tutorial | ✓ | ✓ (primary) | ✓ | ✓ | ✓ | ✓ |
| Case study | ✓ | ✓ | ✓ (primary) | ✓ | | ✓ |
| Comparison / evaluation | | ✓ (primary) | ✓ | | | ✓ |
| ROI calculator | | ✓ (primary) | ✓ | | | ✓ |
| Business case template | | ✓ | ✓ (primary) | | | |

## Step 5: Build a Content Calendar

```mermaid
gantt
    title Content Calendar — 4-Week Sprint
    dateFormat  YYYY-MM-DD
    section LinkedIn
    Post 1 (Thought Leadership)    :done,  p1, 2026-04-01, 1d
    Post 2 (Case Study Teaser)     :done,  p2, 2026-04-03, 1d
    Post 3 (Expert Take)           :       p3, 2026-04-08, 1d
    Post 4 (Data-Driven Insight)  :       p4, 2026-04-10, 1d
    section Blog
    Long-form article (from Post 1):       b1, 2026-04-07, 3d
    Case study full                :       b2, 2026-04-14, 3d
    section Email
    Nurture sequence launch        :       e1, 2026-04-10, 2d
    section Webinar
    Webinar prep & promotion       :       w1, 2026-04-15, 5d
    Webinar live                   :milestone, w2, 2026-04-22, 0d
```

**Calendar rules:**
- LinkedIn posts go first — they validate topics before investing in long-form
- Blog articles are built from validated LinkedIn content
- Email nurture sequences are derived from blog articles
- Webinars are scheduled after sufficient content exists to promote
- Every piece is tracked back to its MOIN grid cell
