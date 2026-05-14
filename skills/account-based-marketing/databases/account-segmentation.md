# Account Segmentation & Prioritization

## The Two-Layer Model

Account segmentation operates on two layers simultaneously:

1. **Tier Model** — How much personalization and resource investment an account receives
2. **List Model** — How likely an account is to generate a sales opportunity this quarter

These are independent. A Tier 1 account can be on any list. A Tier 3 account can also be on any list.

## Layer 1: The 3-Tier Model (Personalization Depth)

```mermaid
flowchart TD
    ALL[All ICP-Qualified Accounts] --> T1
    ALL --> T2
    ALL --> T3
    
    T1["TIER 1: 1:1
    ────────────────
    Fully personalized per account
    Dedicated content creation
    1:1 sales engagement
    Custom playbooks & timelines
    Weekly account-level reviews
    ────────────────
    Count: 5-20 accounts
    ACV threshold: $100K+
    Team: Dedicated 1 marketer + 1 SDR"]
    
    T2["TIER 2: 1:Few
    ────────────────
    Personalized per cluster
    Shared content by challenge type
    1:few sales engagement
    Cluster playbooks
    Bi-weekly cluster reviews
    ────────────────
    Count: 50-200 accounts
    ACV threshold: $50K+
    Team: Shared marketing + SDR pool"]
    
    T3["TIER 3: 1:Many
    ────────────────
    Segment-level personalization
    Automated content delivery
    Scaled engagement programs
    Standard playbooks
    Monthly segment reviews
    ────────────────
    Count: 200+ accounts
    ACV threshold: Any
    Team: Marketing automation + SDR triage"]
```

**Tier assignment rules:**

| Factor | Tier 1 | Tier 2 | Tier 3 |
|---|---|---|---|
| ACV potential | $100K+ | $50K-$100K | Under $50K |
| Strategic value | Named account, reference potential | Cluster representative | Volume play |
| Relationship existing | Prior engagement, warm intro | Some awareness | None |
| Customization needed | Unique playbook | Cluster playbook | Standard program |
| Sales model | Named AE | SDR + AE | SDR triage → AE if qualified |

## Layer 2: The 3-List Model (Opportunity Likelihood)

```mermaid
flowchart TD
    SEG{Evaluate Each Account} --> Q1{Vendor aware?}
    Q1 -->|No| CLUSTER
    Q1 -->|Yes| Q2{Product need evidence?}
    Q2 -->|No| FUTURE
    Q2 -->|Yes| Q3{Engagement active?}
    Q3 -->|Strong| ACTIVE
    Q3 -->|Weak| FUTURE
    
    CLUSTER["CLUSTER ICP
    ────────────────
    Status: Do not know you
    Need: Unknown
    Likelihood: <5%
    ────────────────
    Action: Cluster demand gen &
    brand awareness program
    Content: Thought leadership,
    industry research, webinars
    Outreach: Scaled, not personalized
    ────────────────
    Exit trigger: Account engages
    with content ≥2 times OR
    signal detected"]
    
    FUTURE["FUTURE PIPELINE
    ────────────────
    Status: Know you exist
    Need: Unknown or unconfirmed
    Likelihood: 5-30%
    ────────────────
    Action: 5-10 accounts per SDR/week
    for research, mapping & engaging
    buying committee
    Content: Cluster-specific, use-case
    oriented, educational
    Outreach: Personalized, multi-channel
    ────────────────
    Exit trigger: Product need evidence
    confirmed through conversation
    or signal"]
    
    ACTIVE["ACTIVE FOCUS
    ────────────────
    Status: Know you, engaged
    Need: Confirmed
    Likelihood: >30%
    ────────────────
    Action: Fully personalized 1:1
    engagement. Custom content.
    Sales and marketing aligned.
    Content: 1:1 personalized content
    hubs, business cases, references
    Outreach: Multi-threaded, consultative
    ────────────────
    Exit trigger: Sales opportunity
    created OR account disengages
    for 1 quarter OR disqualified"]
```

## Why This Replaces Account Scoring

Traditional account scoring assigns a numerical score based on engagement signals and intent data. This creates three critical problems:

1. **False confidence.** A high score does not mean the account is sales-ready. The score may be driven by an irrelevant contact or a learning-intent action (reading a blog post), not a buying-intent action (visiting pricing page).

2. **Missing context.** Account scores ignore:
   - Whether the account knows who you are (vendor awareness)
   - Whether there is actual evidence they need what you sell (product need)
   - Whether you have a relationship with anyone there

3. **Delayed action.** Marketing waits for accounts to hit a threshold, then hands them to sales. By then, you may be vendor #5 on their shortlist — too late.

**The 3-List model forces explicit categorization** based on the three factors that actually determine opportunity likelihood: vendor awareness, product need evidence, and relationship depth.

## Account Movement Between Lists

Accounts move between lists based on observable signals:

| Transition | Trigger | Who Acts |
|---|---|---|
| Cluster → Future | Account engages with content ≥2 times; follows key person on LinkedIn; attends webinar | Marketing logs signal, SDR begins research |
| Future → Active | Product need confirmed through conversation; specific initiative or challenge identified; buying committee mapping initiated | SDR escalates to AE, marketing creates 1:1 content |
| Active → Won | Sales opportunity created | AE owns, marketing supports with buyer enablement |
| Active → Future | Account disengages for 1 quarter; no response after 3 outreach attempts | SDR moves to monitoring cadence |
| Future → Cluster | No engagement after 6 months of outreach | Marketing continues cluster programs only |

## Building the Account List: 4 Sources

```mermaid
flowchart LR
    SOURCES[Account Sources] --> S1[1. Intent Data]
    SOURCES --> S2[2. Social Engagement]
    SOURCES --> S3[3. Events & Communities]
    SOURCES --> S4[4. Network & Referrals]
    
    S1 --> S1D["Platforms: 6sense, Bombora,
    Demandbase
    Signal: Researching topics
    related to your solution
    Cost: High
    Best for: Identifying accounts
    in early research phase"]
    
    S2 --> S2D["Platforms: LinkedIn, Twitter
    Signal: Engaging with your
    content or competitors'
    Cost: Low
    Best for: Identifying aware
    and interested accounts"]
    
    S3 --> S3D["Platforms: Industry conferences,
    trade associations, webinars
    Signal: Attending relevant events
    Cost: Medium
    Best for: Accounts actively
    seeking education"]
    
    S4 --> S4D["Sources: Existing customers,
    partners, industry contacts
    Signal: Direct introduction
    Cost: Low
    Best for: Warm entry with
    built-in credibility"]
```

## Account Research Depth by List

| Research Element | Cluster | Future Pipeline | Active Focus |
|---|---|---|---|
| Firmographic data | Yes | Yes | Yes |
| Buying committee mapped | No | Partial (2-3 roles) | Full (all identified roles) |
| Key initiatives identified | No | Yes | Yes, with specific details |
| Challenges documented | No | Surface-level | Deep, from conversations |
| Content engagement tracked | Aggregate | Per account | Per person per account |
| Personalized outreach prepared | No | Yes | Yes, 1:1 customized |
| Business case materials | No | No | Yes, account-specific |
