# ABM Scaling

## From Pilot to Scaled Program

Scaling is not simply doing more of what worked in the pilot. It requires structural changes at each stage:

```mermaid
flowchart TD
    PILOT[Pilot Proven] --> DECISION{Pilot hit
    success criteria?}
    
    DECISION -->|No| REVISE[Revise playbook
    Extend pilot or
    change approach]
    DECISION -->|Yes| OP1[1. Standardize Playbook]
    
    OP1 --> OP2[2. Expand Account List]
    OP2 --> OP3[3. Add Team Members]
    OP3 --> OP4[4. Expand to New Clusters]
    OP4 --> OP5[5. Increase Automation]
    OP5 --> OP6[6. Add Technology]
    
    OP6 --> SCALED[Scaled Program]
    
    REVISE --> PILOT
```

## Stage 1: Standardize the Playbook

Before adding accounts or team members, codify what worked:

| Element | What to Document |
|---|---|
| Account selection criteria | Exact ICP parameters that produced results |
| Prioritization rules | What signals predicted conversion in the pilot |
| Warm-up sequence | Step-by-step with timing, channels, and content |
| Outreach templates | Messages that achieved >30% response rate |
| Content that worked | Engagement data by content type and topic |
| Meeting-to-opportunity conversion | Discovery call structure and qualification questions |
| Weekly review process | Agenda, participants, decisions made |

**Quality benchmark:** A new team member should be able to execute the playbook with 70% accuracy after reading the documentation and receiving one training session.

**Common failure mode:** The playbook is too vague. "Personalized outreach" gets interpreted as "mention the company name." Define what "personalized" means with specific examples, screenshots, and red flags.

## Stage 2: Expand Account List

Add accounts incrementally:

| Expansion Step | Accounts Added | Source | Validation |
|---|---|---|---|
| Add more accounts in same cluster | 50-100 | Same ICP criteria, expanded geography or sub-segment | Same playbook applies |
| Add accounts in adjacent cluster | 50-100 | Similar ICP with different challenge focus | New cluster playbook needed |
| Add accounts in new vertical | 50-100 | New ICP validation required | New playbook + warm-up phase |

**Rule:** Only expand one dimension at a time (accounts, clusters, or verticals). Expanding multiple dimensions simultaneously makes it impossible to attribute results.

## Stage 3: Add Team Members

| Role | When to Add | Ratio |
|---|---|---|
| SDR | When current SDR cannot cover 10 Future Pipeline accounts per week | 1 SDR per 50-75 accounts |
| Content Marketer | When content creation becomes the bottleneck | 1 Content per 3-4 active campaigns |
| AE | When pipeline exceeds current AE capacity | 1 AE per $1-2M pipeline |
| RevOps | When manual reporting takes >4 hours/week | 1 RevOps per program |

**Onboarding new team members:**
1. Read the complete playbook
2. Shadow the ABM lead for 1 week
3. Take over 10 accounts with supervision
4. Take over full workload after 2 weeks
5. Weekly 1:1 for the first month

## Stage 4: Expand to New Clusters

Each new cluster requires:

| Element | Work Required |
|---|---|
| Cluster-specific ICP refinement | Analyze target companies in the cluster for unique characteristics |
| Challenge mapping | Identify the top 3-5 challenges shared across the cluster |
| Content adaptation | Repurpose existing content with cluster-specific examples and language |
| Channel assessment | Verify that the same channels reach this cluster effectively |
| Pilot within the cluster | Run a 4-6 week mini-pilot before full commitment |

## Stage 5: Increase Automation

Automate only what is proven and repeatable:

| Process | Manual (Pilot) | Semi-Automated (Operationalized) | Automated (Scaled) |
|---|---|---|---|
| Account enrichment | Manual LinkedIn research | Clay + manual validation | Automated enrichment + periodic human review |
| Engagement tracking | Spreadsheet | CRM activity logging | Automated scoring with alerts |
| Content distribution | 1:1 email and LinkedIn | Scheduled posts + 1:1 | Automated nurture tracks + 1:1 for Tier 1 |
| Reporting | Manual spreadsheet | CRM dashboards | Automated dashboards + AI insights |
| Lead routing | Manual review | Rules-based routing | Intent-scored routing with human override |

**Rule:** Never automate a process that has not been proven manually first. Automation amplifies both good and bad processes.

## Stage 6: Add Technology

Add technology only when you can articulate the specific gap it fills:

| Gap | Technology | When to Add |
|---|---|---|
| Cannot identify which accounts are researching topics related to your solution | Intent data platform (6sense, Bombora, Demandbase) | When cluster programs are running and you need to detect accounts in early research phase |
| Cannot track who consumes your content and for how long | Content tracking (Paperflite, Docsend) | When you have content hubs for Active Focus accounts |
| Cannot deliver targeted ads to specific account lists | ABM advertising (Demandbase, RollWorks) | When organic reach is insufficient and you have budget for paid |
| Cannot coordinate multi-channel outreach at scale | Outreach/Salesloft + CRM integration | When SDRs are managing 50+ accounts manually |
| Cannot attribute pipeline to specific ABM activities | Revenue attribution platform | When pipeline volume justifies investment in attribution |
