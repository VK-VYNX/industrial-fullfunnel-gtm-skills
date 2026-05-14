# ICP — Ideal Customer Profile

## The 5 Pillars of B2B ICP

```mermaid
flowchart TD
    ICP[ICP] --> P1[Pillar 1: Firmographics]
    ICP --> P2[Pillar 2: Buying Committee]
    ICP --> P3[Pillar 3: Account Qualification]
    ICP --> P4[Pillar 4: Account Segmentation]
    ICP --> P5[Pillar 5: Account Enrichment]
    
    P1 --> P1D["Industry
    Annual revenue
    Employee count
    Geography
    Growth rate"]
    
    P2 --> P2D["Champion profile
    Decision maker profile
    Influencer profile
    Blocker profile
    Committee size"]
    
    P3 --> P3D["Must-have criteria
    Disqualification criteria
    Engagement signals
    Budget indicators
    Need evidence"]
    
    P4 --> P4D["Sub-industry verticals
    Use-case clusters
    Buying patterns
    Maturity level"]
    
    P5 --> P5D["Technology stack
    Hiring patterns
    Recent funding
    Executive changes
    Press releases"]
```

## Pillar 1: Firmographics

Firmographics are the structural characteristics of a company that determine whether it CAN be your customer.

| Attribute | Definition | Example |
|---|---|---|
| Industry | Primary sector of operation | Industrial Automation, Automotive Components, Process Manufacturing |
| Annual Revenue | Company revenue range | $10M-$500M |
| Employee Count | Total headcount | 50-500 |
| Geography | Operating regions | DACH, Nordics, North America |
| Growth Rate | YoY revenue trajectory | >10% YoY |

**How to build firmographics:**
1. Analyze your best existing customers (top 20% by revenue and satisfaction)
2. Identify common characteristics across this group
3. Validate with sales team — do these align with deals they win most often?
4. Apply the Pareto principle: 20% of customers typically generate 80% of revenue

**Revenue analysis example:**

| Vertical | Revenue | % of Total | # of Customers | Avg ACV |
|---|---|---|---|---|
| Industrial Automation | $3.1M | 27.4% | 33 | $94K |
| Automotive Components | $2.0M | 17.7% | 22 | $91K |
| Process Manufacturing | $1.8M | 15.9% | 19 | $95K |
| Electrical Equipment | $1.3M | 11.5% | 15 | $87K |
| Others | $3.1M | 27.4% | 41 | $76K |

The top 4 verticals generate 72.6% of revenue from 58% of customers. This concentration is your firmographic foundation.

## Pillar 2: Buying Committee

See `buying-committee.md` for the full breakdown. At the ICP level, define:

| Role | Count per Account | Seniority | Typical Title Pattern |
|---|---|---|---|
| Champion | 1-2 | Director/Senior Manager | VP Operations, Head of Engineering, Plant Director |
| Decision Maker | 1-2 | VP/C-Level | CFO, COO, VP Supply Chain |
| Influencer | 2-4 | Manager/Director | Engineering Manager, Quality Director, IT Director |
| Blocker | 1-2 | Director/VP | VP of Existing Vendor Relationship, Risk & Compliance |

**Key metric:** In companies with 100-500 employees, an average of 7 people influence a purchasing decision (Harvard Business Review). Map all of them.

## Pillar 3: Account Qualification & Disqualification

**Qualification criteria** (a company MUST meet ALL to be included):

| Criterion | Definition | Pass Threshold |
|---|---|---|
| Revenue fit | Company revenue within ICP range | Within defined range |
| Industry fit | Primary sector matches target vertical | Yes |
| Buying committee accessible | Can identify and reach ≥2 roles | Yes |
| Budget evidence | Indicators of available budget | Hiring, investment, growth signals |
| Need alignment | Evidence the company faces challenges you solve | Signal detected |

**Disqualification criteria** (a company meeting ANY is excluded regardless of other fit):

| Criterion | Why It Disqualifies |
|---|---|
| In-house capability for your solution type | They build, not buy |
| Locked into competitor with long-term contract | Switching cost too high in near term |
| Outside your delivery geography | You cannot serve them effectively |
| ACV below minimum threshold | Unit economics do not work |
| Recent negative experience with similar vendor | Trust barrier too high to overcome in pilot period |

**How to derive disqualification criteria:** Analyze your LOST deals from the past 12 months. Find the common denominators. These become your disqualification rules.

## Pillar 4: Account Segmentation

Beyond firmographics, segment accounts by their specific situation and use case:

| Segment Type | Definition | Example |
|---|---|---|
| By sub-vertical | More specific than industry | Injection moulding vs. CNC machining within Industrial Machinery |
| By use case | Which of your capabilities they need | Process optimization vs. quality compliance vs. automation |
| By buying maturity | How sophisticated their buying process is | First-time buyer vs. experienced evaluator |
| By relationship stage | Your existing connection | Unknown → Aware → Engaged → Active |

**Account clustering by shared challenges:**
Group accounts that face similar problems and would respond to similar messaging. This is the foundation of Tier 2 (1:Few) programs. Example clusters:
- Companies scaling production capacity (common challenge: maintaining quality at volume)
- Companies implementing Industry 4.0 / digital transformation (common challenge: integrating legacy with new systems)
- Companies expanding to new markets (common challenge: compliance and localization)

## Pillar 5: Account Enrichment

Enrichment adds context beyond firmographics. Sources:

| Source | What It Reveals | Cost |
|---|---|---|
| LinkedIn | Role changes, content engagement, hiring patterns | Low |
| Job postings | Technology stack, growth areas, budget direction | Free |
| Press releases | Strategic initiatives, partnerships, expansion plans | Free |
| Conference speaker lists | Thought leadership areas, company priorities | Free |
| Intent data platforms | Active research topics, competitor evaluation | Medium-High |
| Industry reports | Market trends, benchmark data | Medium |

## The Diver Survey Method

The most effective way to build and validate your ICP is through structured customer interviews.

**6 question groups:**

1. **Research process:** How do you typically learn about solutions in this space? Where do you look first? Who do you ask?
2. **Decision-making process:** Who is involved? What are the stages? What criteria matter most?
3. **Value perception:** What does success look like? How would you measure it? What would make this a "must-have" vs. "nice-to-have"?
4. **Challenges:** What are the top 3 obstacles you face today? What have you tried? Where did previous solutions fall short?
5. **Channels:** Which publications do you read? Which events do you attend? Which communities are you part of?
6. **Buying triggers:** What events or changes typically prompt you to start evaluating solutions?

**Getting customers to agree to interviews:**
- Use personalized video messages from the CEO or senior leader
- Frame the interview as collaboration, not a sales call
- Offer to share the research findings back
- Keep it to 20-30 minutes

## ICP vs. Buyer Persona

| | ICP | Buyer Persona |
|---|---|---|
| Scope | Company-level | Individual-level |
| Primary use | Account selection and qualification | Messaging and content personalization |
| Key attributes | Firmographics, qualification, segmentation | Role, goals, challenges, objections, content preferences |
| Relationship | ICP contains buyer personas | Buyer personas are a subset of ICP |

**Rule:** Define your ICP first. Buyer personas are people within ICP companies. Never build personas without an ICP — you will end up with messages that resonate with individuals at companies that cannot buy from you.
