# Database Overview

## Entity Relationship Diagram

```mermaid
erDiagram
    DEMAND_LEVELS ||--o{ CONTENT_PILLARS : "shapes content strategy"
    DEMAND_LEVELS ||--o{ CHANNEL_MATRIX : "determines channel mix"
    DEMAND_LEVELS ||--o{ AUDIENCE_TAXONOMY : "defines audience priority"
    DEMAND_LEVELS ||--o{ METRICS_FRAMEWORK : "sets measurement focus"
    CONTENT_PILLARS ||--o{ CHANNEL_MATRIX : "informs channel selection"
    CONTENT_PILLARS ||--o{ AUDIENCE_TAXONOMY : "tailors content by audience"
    CONTENT_PILLARS ||--o{ METRICS_FRAMEWORK : "defines content KPIs"
    CHANNEL_MATRIX ||--o{ AUDIENCE_TAXONOMY : "targets specific audiences"
    CHANNEL_MATRIX ||--o{ METRICS_FRAMEWORK : "tracks channel performance"
    AUDIENCE_TAXONOMY ||--o{ METRICS_FRAMEWORK : "measures audience engagement"

    DEMAND_LEVELS {
        string id PK
        string name
        string timeframe
        string buying_intent
        string strategy
        string example_metrics
    }

    CONTENT_PILLARS {
        string id PK
        string stage
        string content_types
        string audience
        string demand_level_ref FK
    }

    CHANNEL_MATRIX {
        string id PK
        string channel_name
        string type
        string cost_tier
        string reach_type
        string best_demand_level FK
        string effort_level
    }

    AUDIENCE_TAXONOMY {
        string id PK
        string audience_name
        string who_they_are
        string why_they_matter
        string how_to_engage
        string what_content_works
    }

    METRICS_FRAMEWORK {
        string id PK
        string metric_name
        string category
        string demand_level_ref FK
        string measurement_method
    }
```

## Entity Summary

| Entity | Description | Key Fields | Relationships |
|---|---|---|---|
| **Demand Levels** | The 3 stages of buyer demand intensity (Content, Solution, Vendor) | name, timeframe, buying intent | Foundational — shapes all other entities |
| **Content Pillars** | Content types mapped to 7 buyer journey stages | stage, content types, audience | Links to Demand Levels for strategy alignment |
| **Channel Matrix** | Distribution channels with cost, reach, and suitability ratings | channel name, cost tier, reach type, effort level | Maps to Demand Levels and Content Pillars |
| **Audience Taxonomy** | The 5 key audience segments for demand generation | audience name, engagement approach | Informs Content Pillars and Channel Matrix targeting |
| **Metrics Framework** | KPIs and measurement criteria by demand level and channel | metric name, category, measurement method | Ties back to Demand Levels and Channel performance |
