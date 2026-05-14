# Demand Gen Skill — Workflow Overview

## Master Workflow Diagram

```mermaid
flowchart TD
    A[demand-gen-engine-build.md<br/>3-Pillar Demand Gen Engine] --> B[content-strategy-development.md<br/>Content Strategy & MOIN]
    B --> C[content-distribution.md<br/>Content Distribution]
    A --> D[linkedin-demand-gen.md<br/>LinkedIn Demand Gen]
    D --> C
    C --> E[demand-capture.md<br/>Demand Capture]
    A --> E
    E --> F[buyer-enablement.md<br/>Buyer Enablement]
    F --> G[Revenue & Expansion]

    style A fill:#1a1a2e,color:#e0e0ff,stroke:#4a4a8a
    style B fill:#16213e,color:#e0e0ff,stroke:#4a4a8a
    style C fill:#0f3460,color:#e0e0ff,stroke:#4a4a8a
    style D fill:#533483,color:#e0e0ff,stroke:#4a4a8a
    style E fill:#e94560,color:#fff,stroke:#b8354d
    style F fill:#2b9348,color:#e0ffe0,stroke:#1e6b32
    style G fill:#ffd700,color:#1a1a2e,stroke:#b8960f
```

## Workflow Index

| # | Workflow | File | Trigger | Output |
|---|----------|------|---------|--------|
| 1 | 3-Pillar Demand Gen Engine | `demand-gen-engine-build.md` | New GTM initiative or quarterly planning | Full demand gen system design with ICP, journey map, channels, and capture plan |
| 2 | Content Strategy Development | `content-strategy-development.md` | ICP defined, buyer journey mapped | MOIN grid, content calendar, quality-scored content plan |
| 3 | Content Distribution | `content-distribution.md` | Content assets created | Distribution plan across 5 channels, repurposing schedule, LinkedIn launch playbook |
| 4 | LinkedIn Demand Gen | `linkedin-demand-gen.md` | Executive thought leadership initiative launched | Posting cadence, engagement tool setup, PPC warm-up plan, metrics dashboard |
| 5 | Demand Capture | `demand-capture.md` | Demand generation activities producing awareness | Inbound capture paths, allbound ABM sequences, ICP-qualified retargeting |
| 6 | Buyer Enablement | `buyer-enablement.md` | Qualified opportunities entering pipeline | Business case templates, TCO models, objection handlers, reference program, content hubs |

## How Workflows Connect

1. **Engine Build** is the foundation — it defines ICP, buyer journey, and the overall system architecture.
2. **Content Strategy** translates the engine design into a content plan using the MOIN process.
3. **LinkedIn Demand Gen** is a specialized channel workflow that feeds into content creation and distribution.
4. **Content Distribution** takes all created content and pushes it through owned, borrowed, paid, and social channels.
5. **Demand Capture** converts the awareness and interest generated into pipeline — both inbound and allbound.
6. **Buyer Enablement** accelerates deals already in pipeline, increasing win rates by equipping champions with decision-making tools.

```mermaid
flowchart LR
    subgraph Pillar1[Awareness & Demand Gen]
        A1[Engine Build]
        A2[Content Strategy]
        A3[LinkedIn Demand Gen]
    end

    subgraph Pillar2[Content Distribution]
        B1[Content Distribution]
    end

    subgraph Pillar3[Demand Capture]
        C1[Demand Capture]
        C2[Buyer Enablement]
    end

    Pillar1 --> Pillar2 --> Pillar3
```
