# Global Development Intelligence Lakehouse

## End-to-End System Architecture

The Global Development Intelligence Lakehouse is a
production-style data engineering portfolio project built
using Databricks, Apache Spark, PySpark, SQL, Delta Lake,
Unity Catalog and Medallion Architecture.

The platform processes World Bank World Development
Indicators and delivers validated analytical datasets
for business intelligence and development analysis.

## 1. Data Architecture

```mermaid
flowchart TD

    A["World Bank - World Development Indicators"]

    A --> B1["Wide CSV Dataset"]
    A --> B2["SDMX Dataset"]

    subgraph B["BRONZE - Raw Data Ingestion"]
        B1 --> C1["wdi_wide"]
        B2 --> C2["wdi_sdmx"]
    end

    subgraph S["SILVER - Data Transformation"]
        D["wdi_observations"]
        E["Data Quality and Source Reconciliation"]
    end

    C2 --> D
    C1 -.-> E
    D --> E

    subgraph G["GOLD - Dimensional Model"]
        F["Fact WDI Observations"]
        G1["Economy Dimension"]
        G2["Indicator Dimension"]
        G3["Time Dimension"]
        G4["Statistical Series Dimension"]
    end

    E --> F
    E --> G1
    E --> G2
    E --> G3
    E --> G4

    subgraph M["GOLD - Business Marts"]
        H1["Economic Development"]
        H2["Population and Demographics"]
        H3["Healthcare"]
        H4["Education"]
        H5["Environment and Energy"]
        H6["Global Development"]
    end

    F --> M
    G1 --> M
    G2 --> M
    G3 --> M
    G4 --> M

    M --> I["SQL Serving Layer - 5 Analytical Views"]
    I --> J["Power BI - Future Integration"]

    classDef source fill:#17476d,stroke:#2563eb,color:#fff
    classDef bronze fill:#95552b,stroke:#b87333,color:#fff
    classDef silver fill:#667585,stroke:#94a3b8,color:#fff
    classDef gold fill:#9a701c,stroke:#eab308,color:#fff
    classDef analytics fill:#16665a,stroke:#14b8a6,color:#fff

    class A,B1,B2 source
    class C1,C2 bronze
    class D,E silver
    class F,G1,G2,G3,G4,H1,H2,H3,H4,H5,H6 gold
    class I,J analytics
```

## 2. Operational Architecture

```mermaid
flowchart TD

    A["Databricks Lakeflow Job"]
    B["07 - Pipeline Orchestration"]
    C["06 - Incremental WDI Ingestion"]
    D["Isolated TEST Execution"]
    E["Delta MERGE and Replay Validation"]
    F["External Batch and Downstream Validation"]
    G["Retry and Failure Handling"]
    H["Operational Audit Tables"]
    I["08 - Monitoring and Data Quality"]
    J["Quality Gates and Regression Checks"]
    K["Operational Health Report"]
    L["Existing Lakehouse Tables and SQL Views"]

    A --> B
    B --> C
    B --> G
    C --> D
    D --> E
    D --> F

    B --> H
    E --> H
    F --> H
    G --> H

    H --> I
    L --> I

    I --> J
    J --> K

    classDef control fill:#17476d,stroke:#2563eb,color:#fff
    classDef process fill:#7046a1,stroke:#a78bfa,color:#fff
    classDef audit fill:#95552b,stroke:#f59e0b,color:#fff
    classDef quality fill:#16665a,stroke:#14b8a6,color:#fff

    class A,B,G control
    class C,D,E,F process
    class H,L audit
    class I,J,K quality
```

## 3. Architecture Components

| Layer | Responsibility |
|---|---|
| Source | World Bank development indicators |
| Bronze | Raw dataset ingestion and preservation |
| Silver | Cleansing, standardization and validation |
| Gold | Dimensional modeling and business marts |
| Serving | Analytical SQL views and business KPIs |
| Consumption | Analytical SQL queries and validated serving views |
| Incremental Processing | New and revised record handling |
| Orchestration | Execution control and retry management |
| Monitoring | Audit analysis, quality gates and regression testing |

## 4. Validated Project Scale

| Metric | Value |
|---|---:|
| Source data size, uncompressed | Approximately 4.1 GB |
| Validated observations | 9,045,734 |
| Statistical series | 294,460 |
| Reference areas | 265 |
| Development indicators | 1,498 |
| Historical coverage | 1960-2025 |
| Business KPIs | 30 |
| Business marts | 6 |
| Analytical serving views | 5 |
| Validated core lakehouse tables | 16 |
| Passing consolidated quality audit checks | 145 |
| Passing orchestration validation checks | 123 |
| Passing monitoring stages | 14 |

## 5. Execution Scope

The baseline lakehouse was implemented and validated
using the World Bank dataset snapshot.

Incremental ingestion and orchestration were validated
in isolated TEST mode, including retry recovery,
idempotency, failure isolation and table protection.

The monitoring framework reads existing persistent
tables without modifying them and creates session-scoped
temporary monitoring views.

Production-wide incremental refresh, complete job-level
audit correlation and a production freshness SLA remain
future enhancements.
