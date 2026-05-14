# Demand Capture

## Overview

Demand capture is the process of converting awareness and interest into pipeline. It operates in two modes: **inbound** (prospects self-identify) and **allbound** (you proactively capture demand from accounts showing signals).

```mermaid
flowchart TD
    A[Demand Generated<br/>from awareness activities] --> B{How is demand captured?}

    B --> C[Inbound Demand Capture]
    B --> D[Allbound Demand Capture]

    C --> C1[High-intent channels]
    C --> C2[Review platforms]
    C --> C3[Qualified retargeting]

    D --> D1[ABM approach]
    D --> D2[Progressive profiling]
    D --> D3[Personalized email nurturing]
    D --> D4[Sales-assisted conversion]

    C1 & C2 & C3 --> E[Qualified Pipeline]
    D1 & D2 & D3 & D4 --> E
```

## Key Principle

> **Do not waste demand capture resources on accounts that do not fit ICP.**

97% of budget is wasted when driving cold, low-intent traffic to landing pages. The demand capture system must filter for ICP fit *before* investing sales and marketing resources.

```mermaid
flowchart LR
    A[100% of inbound leads] --> B{ICP fit?}
    B -->|3% fit| C[Invest sales &<br/>marketing resources]
    B -->|97% do not fit| D[Do not invest<br/>or nurture lightly]
    C --> E[Qualified Pipeline]
    D --> F[Marketing automation only<br/>no SDR time]
```

## Approach 1: Inbound Demand Capture

### High-Intent Channels

```mermaid
flowchart TD
    A[High-Intent Inbound] --> B[Pricing Page]
    A --> C[Demo Request Form]
    A --> D[Contact Form]
    A --> E[Free Trial / Freemium Signup]

    B --> F[Prospect is evaluating<br/>cost and commitment]
    C --> G[Prospect is ready<br/>to talk to sales]
    D --> H[Prospect has a<br/>specific need]
    E --> I[Prospect wants to<br/>experience the product]
```

**Optimization priorities for high-intent channels:**

| Channel | Conversion Goal | Key Optimization |
|---------|----------------|-----------------|
| Pricing page | Demo request or trial signup | Clear pricing, reduce friction, social proof |
| Demo request form | Form completion | Fewer fields, instant confirmation, fast SDR follow-up |
| Contact form | Form completion | Route by company size, auto-respond with relevant content |
| Free trial | Activation | Guided onboarding, in-app messaging, sales outreach at activation triggers |

### Review Platforms

```mermaid
flowchart LR
    A[G2] --> B[Capterra]
    B --> C[Gartner Peer Insights]
    C --> D[TrustRadius]
    D --> E[Prospect researches<br/>on review sites]
    E --> F[High-intent signal<br/>— they are comparing vendors]
```

**Review platform strategy:**
1. **Claim and optimize** all review profiles
2. **Generate reviews** from happy customers (systematic outreach)
3. **Respond to all reviews** — positive and negative
4. **Monitor competitor profiles** for positioning insights
5. **Use review data** in sales conversations and content

### Qualified Retargeting

```mermaid
flowchart TD
    A[Website Visitor] --> B{Match to ICP?}
    B -->|Yes — fits ICP| C[Add to retargeting<br/>audience]
    B -->|No — does not fit ICP| D[Do not retarget<br/>or retarget lightly]

    C --> E[Show high-intent CTAs<br/>demo, pricing, trial]
    E --> F[Drive to conversion<br/>page]
    F --> G[SDR follows up<br/>immediately]
```

**Qualified retargeting rules:**
- **Only retarget accounts that match ICP** — firmographic, technographic, or behavioral signals
- **Exclude current customers** from prospecting campaigns
- **Exclude competitors** (identify by IP or company name)
- **Bid higher** for accounts showing multiple engagement signals
- **Day-part**: Show ads during business hours in the prospect's timezone

## Approach 2: Allbound Demand Capture

```mermaid
flowchart TD
    A[Target Account Identified] --> B[Multi-channel engagement]
    B --> C[LinkedIn outreach]
    B --> D[Email sequence]
    B --> E[Direct mail / gifting]
    B --> F[Phone calls]

    C & D & E & F --> G[Account shows<br/>engagement signal]
    G --> H[Sales engages<br/>with personalized context]
    H --> I[Meeting booked]
```

### ABM Approach

```mermaid
flowchart LR
    A[Tier 1 Accounts<br/>High fit, high intent] --> B[1:1 personalized<br/>multi-threaded outreach]
    C[Tier 2 Accounts<br/>High fit, some intent] --> D[1:few personalized<br/>by segment]
    E[Tier 3 Accounts<br/>Fit but no intent yet] --> F[1:many nurture<br/>via automation]
```

| Tier | Accounts | Investment Per Account | Channels |
|------|----------|----------------------|----------|
| Tier 1 | 10-25 | High — custom content, gifting, dedicated SDR | LinkedIn + email + phone + direct mail + personalized content hub |
| Tier 2 | 50-200 | Medium — personalized by segment | LinkedIn + email + retargeting |
| Tier 3 | 200-1000 | Low — automated nurture | Email + retargeting + content |

### Progressive Profiling

```mermaid
flowchart TD
    A[Touch 1: LinkedIn post<br/>Prospect reads content] --> B[Touch 2: Retargeted ad<br/>Clicks to blog]
    B --> C[Touch 3: Gated content<br/>Provides email]
    C --> D[Touch 4: Email nurture<br/>Clicks to pricing]
    D --> E[Touch 5: SDR outreach<br/>with full context]
    E --> F[Touch 6: Demo request<br/>Full profile captured]
```

**Progressive profiling principle**: Ask for information incrementally. Never ask for everything upfront. Each interaction should ask for just one additional piece of data.

| Interaction | Data Collected |
|------------|---------------|
| First gated content | Email only |
| Second content download | Company name + role |
| Pricing page visit | Budget timeline (inferred from behavior) |
| Demo request | Full BANT data |
| Sales conversation | Decision-making process, technical requirements |

### Personalized Email Nurturing

```mermaid
flowchart LR
    A[Email 1: Value-first<br/>Share relevant insight<br/>or content] --> B[Email 2: Proof<br/>Share case study<br/>from their industry]
    B --> C[Email 3: Differentiation<br/>Contrast approach<br/>vs. competitors]
    C --> D[Email 4: CTA<br/>Invite to meeting<br/>or demo]
    D --> E{Responded?}
    E -->|Yes| F[Hand to SDR]
    E -->|No| G[Continue nurture<br/>or deprioritize]
```

### Sales-Assisted Conversion

```mermaid
flowchart TD
    A[Prospect shows<br/>high-intent signal] --> B[SDR receives<br/>real-time alert]
    B --> C[SDR calls within<br/>5 minutes]
    C --> D{Reach the<br/>prospect?}
    D -->|Yes| E[Personalized conversation<br/>referencing their activity]
    D -->|No| F[Send personalized<br/>follow-up email]
    F --> G[LinkedIn connection<br/>request with context]
    G --> H[Continue multi-channel<br/>follow-up cadence]
```

**Speed to lead**: The odds of qualifying a lead decrease by 10x when the first call is made 5+ minutes after submission vs. within 5 minutes.

## Demand Capture Funnel

```mermaid
flowchart TD
    A[1,000 Target Accounts<br/>Aware of Brand] --> B[300 Visit Website]
    B --> C[100 Engage with Content]
    C --> D[30 Provide Contact Info]
    D --> E[10 Meet ICP Criteria]
    E --> F[3 Become SQLs]
    F --> G[1 Closes]

    style A fill:#1a1a2e,color:#e0e0ff
    style G fill:#2b9348,color:#fff
```

**At each stage, the ICP filter applies.** The goal is not more leads — it is more qualified pipeline from accounts that can actually become customers.
