# Gold Layer — Dimensional Data Model

## 1. Modeling Objective

The Gold layer implements a dimensional data model
to support analytical querying, historical trend analysis,
development indicator comparison and business intelligence.

The model contains a central observation fact table
connected to four analytical dimensions.

## 2. Logical Star Schema

```mermaid
erDiagram

    DIM_ECONOMY ||--o{ FACT_WDI_OBSERVATIONS : economy_key

    DIM_INDICATOR ||--o{ FACT_WDI_OBSERVATIONS : indicator_key

    DIM_TIME ||--o{ FACT_WDI_OBSERVATIONS : time_key

    DIM_STATISTICAL_SERIES ||--o{ FACT_WDI_OBSERVATIONS : series_key

    DIM_ECONOMY {
        key economy_key PK
    }

    DIM_INDICATOR {
        key indicator_key PK
    }

    DIM_TIME {
        key time_key PK
    }

    DIM_STATISTICAL_SERIES {
        key series_key PK
    }

    FACT_WDI_OBSERVATIONS {
        key observation_id PK
        key economy_key FK
        key indicator_key FK
        key time_key FK
        key series_key FK
        numeric obs_value
    }
```

The diagram represents logical relationships and selected
attributes rather than the complete physical column schema.
PK and FK labels describe logical keys validated by quality
checks, not necessarily enforced database constraints.

## 3. Fact Table

### fact_wdi_observations

**Grain:** One validated annual observation for a
statistical series.

| Attribute | Purpose |
|---|---|
| observation_id | Unique observation identifier |
| economy_key | Economy dimension reference |
| indicator_key | Indicator dimension reference |
| time_key | Historical time dimension reference |
| series_key | Statistical series dimension reference |
| obs_value | Observed development indicator value |

Total validated records: 9,045,734.

## 4. Dimension Tables

| Dimension | Logical Key | Snapshot Records |
|---|---|---:|
| dim_economy | economy_key | 265 |
| dim_indicator | indicator_key | 1,498 |
| dim_time | time_key | 66 |
| dim_statistical_series | series_key | 294,460 |

### Economy Dimension

Provides geographical and economic reference context
for development observations.

### Indicator Dimension

Provides reference information for World Bank
development indicators.

### Time Dimension

Supports historical analysis across 66 years,
from 1960 through 2025.

### Statistical Series Dimension

Represents statistical series and their associated
reference context.

## 5. Business Mart Layer

```mermaid
flowchart TD

    A["Gold Dimensional Model"]

    A --> B["Economic Development"]
    A --> C["Population and Demographics"]
    A --> D["Healthcare"]
    A --> E["Education"]
    A --> F["Environment and Energy"]
    A --> G["Global Development"]

    B --> H["Analytical Consumption"]
    C --> H
    D --> H
    E --> H
    F --> H
    G --> H
```

| Business Mart | Snapshot Records |
|---|---:|
| mart_economic_development | 15,455 |
| mart_population_demographics | 17,490 |
| mart_healthcare | 17,210 |
| mart_education | 11,452 |
| mart_environment_energy | 14,275 |
| mart_global_development | 17,490 |

Additional analytical reference tables:

| Table | Snapshot Records |
|---|---:|
| dim_reference_area | 265 |
| dim_business_kpi | 30 |

## 6. Data Integrity Validation

The dimensional model was validated through the
following quality and regression checks.

| Validation | Result |
|---|---|
| Duplicate observations | 0 |
| Null observation identifiers | 0 |
| Null observation values | 0 |
| Unmatched economy keys | 0 |
| Unmatched indicator keys | 0 |
| Unmatched time keys | 0 |
| Unmatched statistical series keys | 0 |
| Missing or modified Silver-to-Gold records | 0 |
| Unexpected or modified Silver-to-Gold records | 0 |

All four dimensional referential integrity checks passed.

All snapshot fact records included in the reconciliation
matched between the Silver and Gold layers.

## 7. Design Benefits

- Simplified analytical queries
- Explicit fact table grain
- Consistent dimension references
- Historical trend analysis
- Reusable business-specific marts
- Validated referential integrity
- Business intelligence consumption
- Support for incremental processing and regression testing

The model provides a validated analytical foundation
for the Global Development Intelligence Lakehouse.
