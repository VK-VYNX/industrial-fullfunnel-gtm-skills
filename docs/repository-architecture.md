# Repository Architecture

This flowchart shows how humans and AI agents should navigate the repository, select the right skill, and combine the two skills into an industrial full-funnel GTM system.

```mermaid
flowchart TD
    U["Human Strategist or AI Agent"] --> R["README.md<br/>Repository orientation"]

    R --> SSG["docs/skill-selection-guide.md<br/>Choose the right skill path"]
    R --> MO["docs/methodology-overview.md<br/>Full-funnel operating model"]
    R --> IA["docs/industrial-adaptation-notes.md<br/>Industrial GTM context"]
    R --> SCM["docs/source-coverage-map.md<br/>Concept-to-file map"]
    R --> ADN["docs/anonymized-example-design-notes.md<br/>Example usage rules"]

    subgraph GOV["Repository Governance"]
        L["LICENSE"]
        C["CONTRIBUTING.md"]
        CL["CHANGELOG.md"]
    end

    R --> GOV

    SSG --> Q1{"Primary GTM problem?"}

    Q1 -->|"Create awareness,<br/>authority, content,<br/>distribution, capture"| DG["skills/demand-generation/"]
    Q1 -->|"Select accounts,<br/>research committees,<br/>warm up, activate,<br/>align sales and marketing"| ABM["skills/account-based-marketing/"]
    Q1 -->|"Long-cycle industrial revenue system"| BOTH["Use both skills together"]

    BOTH --> DG
    BOTH --> ABM

    subgraph DG_SKILL["Demand Generation Skill"]
        DG0["SKILL.md<br/>Identity and operating principles"]
        DG1["frameworks.md<br/>Demand waterfall, demand levels, positioning"]
        DG2["databases/<br/>Demand levels, content pillars, channels, audiences, metrics"]
        DG3["workflows/<br/>Engine build, content strategy, distribution, capture, buyer enablement"]
        DG4["integrations/<br/>LinkedIn, SEO, paid, communities"]
        DG5["customization/<br/>Industrial, conservative markets, long sales cycles, unknown brands"]
        DG6["templates/<br/>MOIN, calendar, content hub, business case, engagement thresholds"]
    end

    DG --> DG0 --> DG1 --> DG2 --> DG3
    DG3 --> DG4
    DG3 --> DG5
    DG3 --> DG6

    subgraph ABM_SKILL["Account-Based Marketing Skill"]
        ABM0["SKILL.md<br/>Identity and ABM-fit criteria"]
        ABM1["frameworks.md<br/>Full-funnel ABM, tiers, 3-list model, intent, pilot"]
        ABM2["databases/<br/>ICP, segmentation, buying committee, goals, readiness"]
        ABM3["workflows/<br/>Strategy, list building, research, warm-up, activation, scaling, alignment"]
        ABM4["integrations/<br/>LinkedIn ABM"]
        ABM5["customization/<br/>Industrial, conservative markets, long cycles, small teams"]
        ABM6["templates/<br/>ICP, research, pilot memo, weekly review, alignment diagnostic"]
    end

    ABM --> ABM0 --> ABM1 --> ABM2 --> ABM3
    ABM3 --> ABM4
    ABM3 --> ABM5
    ABM3 --> ABM6

    DG2 -. "ICP and account selection depend on" .-> ABM2
    DG3 -. "Demand signals feed" .-> ABM3
    ABM3 -. "Account insights inform" .-> DG3
    ABM6 -. "Alignment and review cadence support" .-> DG6

    subgraph EX["Anonymized Industrial Examples"]
        E1["Calibration and validation services"]
        E2["Pharma packaging machinery"]
        E3["Food processing equipment"]
        E4["Biomass equipment"]
        E5["Transformer manufacturing"]
        E6["Manufacturing services"]
        E7["Industrial electronics"]
        E8["Specialty chemicals"]
    end

    ADN --> EX
    EX --> DG
    EX --> ABM

    DG3 --> OUT1["Demand Generation Outputs<br/>Awareness, content engine, distribution system, demand capture, buyer enablement"]
    ABM3 --> OUT2["ABM Outputs<br/>ICP, account list, buying committee map, warm-up plays, activation plays, alignment cadence"]

    OUT1 --> SYS["Industrial Full-Funnel GTM System"]
    OUT2 --> SYS

    SYS --> REV["Revenue Outcomes<br/>Qualified pipeline, shorter sales cycles, higher win rates, expansion readiness"]

    classDef repo fill:#111827,color:#ffffff,stroke:#374151,stroke-width:1px;
    classDef docs fill:#e0f2fe,color:#0c4a6e,stroke:#0284c7,stroke-width:1px;
    classDef skill fill:#ecfdf5,color:#064e3b,stroke:#059669,stroke-width:1px;
    classDef example fill:#fff7ed,color:#7c2d12,stroke:#ea580c,stroke-width:1px;
    classDef output fill:#f5f3ff,color:#4c1d95,stroke:#7c3aed,stroke-width:1px;
    classDef decision fill:#fef9c3,color:#713f12,stroke:#ca8a04,stroke-width:1px;

    class R,U repo;
    class SSG,MO,IA,SCM,ADN docs;
    class DG,DG0,DG1,DG2,DG3,DG4,DG5,DG6,ABM,ABM0,ABM1,ABM2,ABM3,ABM4,ABM5,ABM6 skill;
    class E1,E2,E3,E4,E5,E6,E7,E8 example;
    class OUT1,OUT2,SYS,REV output;
    class Q1 decision;
```
