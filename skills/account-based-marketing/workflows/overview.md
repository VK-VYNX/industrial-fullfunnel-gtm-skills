# Workflows Overview

All ABM workflows are interconnected. This master flowchart shows how they relate:

```mermaid
flowchart TD
    READINESS[Readiness Check] --> ICP[ICP Definition]
    ICP --> LIST[Account List Building]
    LIST --> SEG[Segmentation & Prioritization]
    SEG --> RESEARCH[Account Research & Enrichment]
    
    RESEARCH --> WARMUP[Warm-Up Programs]
    RESEARCH --> DEV[Account Development]
    
    WARMUP --> |Engagement threshold reached| DEV
    DEV --> |Product need confirmed| ACTIV[Account Activation]
    
    ACTIV --> |Opportunity created| PIPELINE[Pipeline Management]
    PIPELINE --> |Deal won| EXPAND[Expansion & Advocacy]
    
    WARMUP -.->|Tier 3 accounts| SCALED[Scaled Programs]
    DEV -.->|Tier 2 accounts| CLUSTER[Cluster Programs]
    ACTIV -.->|Tier 1 accounts| PERSONAL[1:1 Programs]
    
    METRICS[Metrics & Reporting] -.->|Feedback loop| READINESS
    METRICS -.->|Feedback loop| SEG
    METRICS -.->|Feedback loop| ACTIV
    
    style READINESS fill:#ffcdd2
    style ICP fill:#f8bbd0
    style LIST fill:#e1bee7
    style SEG fill:#d1c4e9
    style RESEARCH fill:#c5cae9
    style WARMUP fill:#bbdefb
    style DEV fill:#b3e5fc
    style ACTIV fill:#b2ebf2
    style PIPELINE fill:#b2dfdb
    style EXPAND fill:#c8e6c9
    style METRICS fill:#fff9c4
```

## Workflow Index

| Workflow | File | Trigger | Output |
|---|---|---|---|
| ABM Strategy Development | `abm-strategy-development.md` | Organization decides to pursue ABM | Complete strategy document with 8 pillars |
| Account List Building | `account-list-building.md` | ICP defined | Qualified, prioritized account list |
| Account Research & Enrichment | `account-research.md` | Account list built | Deep account intelligence per target |
| Warm-Up Playbook | `warm-up-playbook.md` | Accounts identified, not yet aware | Accounts moved from Cluster to Future Pipeline |
| Activation Playbook | `activation-playbook.md` | Product need evidence confirmed | Sales opportunities created |
| ABM Pilot Launch | `abm-pilot-launch.md` | Strategy and team ready | Running pilot with 20-50 accounts |
| ABM Scaling | `abm-scaling.md` | Pilot proven successful | Operationalized and scaled program |
| Sales-Marketing Alignment | `sales-marketing-alignment.md` | Before and during ABM program | Aligned goals, KPIs, processes |
