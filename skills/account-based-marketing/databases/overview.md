# Databases Overview — Entity Relationship Diagram

The ABM skill operates on the following entities and their relationships:

```mermaid
erDiagram
    ICP ||--o{ TARGET_ACCOUNT : "qualifies"
    ICP {
        string firmographics
        string buying_committee_structure
        string qualification_criteria
        string disqualification_criteria
        string segmentation
        string enrichment_sources
    }
    
    TARGET_ACCOUNT ||--o{ BUYING_COMMITTEE_MEMBER : "contains"
    TARGET_ACCOUNT {
        string company_name
        string tier
        string list_status
        string engagement_level
        string product_need_evidence
        string vendor_awareness
    }
    
    TARGET_ACCOUNT ||--o{ ABM_PLAYBOOK : "assigned"
    TARGET_ACCOUNT {
        string industry
        string revenue
        string geo
        string tech_stack
        string initiatives
    }
    
    BUYING_COMMITTEE_MEMBER {
        string name
        string role_type
        string engagement_status
        string objections
        string content_consumed
    }
    
    ABM_GOAL ||--o{ ABM_PLAYBOOK : "drives"
    ABM_GOAL {
        string goal_type
        string target_metric
        string timeline
    }
    
    ABM_PLAYBOOK {
        string playbook_type
        string stage
        string channels
        string content_required
        string owner
    }
    
    ABM_PLAYBOOK ||--o{ CONTENT_ASSET : "uses"
    CONTENT_ASSET {
        string type
        string stage_alignment
        string cluster_alignment
        string format
    }
    
    TARGET_ACCOUNT ||--o{ ENGAGEMENT_EVENT : "generates"
    ENGAGEMENT_EVENT {
        string event_type
        string timestamp
        string channel
        string intent_level
    }
```

## Entity Summary

| Entity | Primary Key | Description | Detail File |
|---|---|---|---|
| ICP | Firmographic criteria | The definition of which companies are worth targeting | `icp.md` |
| Target Account | Company name | A specific company that meets ICP criteria | `account-segmentation.md` |
| Buying Committee Member | Name + Company | A person within a target account who influences the buying decision | `buying-committee.md` |
| ABM Goal | Goal type | Which of the 4 ABM outcomes this program targets | `abm-goals.md` |
| ABM Playbook | Playbook type | The sequence of activities to engage an account | (in `workflows/`) |
| Content Asset | Type + Stage | A piece of content mapped to buyer journey stage and account cluster | (in `workflows/`) |
| Engagement Event | Event type + timestamp | Any observable interaction between the account and your brand | `metrics-and-reporting.md` |
