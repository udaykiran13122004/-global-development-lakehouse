# Global Development Intelligence Lakehouse

Production-style end-to-end data engineering project
using Databricks, Apache Spark, PySpark, SQL, Delta Lake,
Unity Catalog and Medallion Architecture.

## Project Overview

The Global Development Intelligence Lakehouse transforms
World Bank World Development Indicators into validated,
structured and analytics-ready datasets for investigating
global economic and social development.

The project demonstrates a complete data engineering
workflow, including data ingestion, transformation,
dimensional modeling, analytical data marts, incremental
processing, orchestration, data quality assurance and
operational monitoring.

The baseline lakehouse uses real-world historical data.
Incremental processing and orchestration were validated
using isolated TEST-mode executions.

## Project Highlights

| Metric | Result |
|---|---:|
| Raw source data size (uncompressed) | Approximately 4.1 GB |
| Validated fact observations | 9,045,734 |
| Statistical series | 294,460 |
| Reference areas | 265 |
| Development indicators | 1,498 |
| Historical coverage | 1960-2025 |
| Historical years | 66 |
| Core lakehouse tables | 16 |
| Business data marts | 6 |
| Business KPIs | 30 |
| Analytical SQL views | 5 |
| Consolidated quality audit checks passed | 145/145 |
| Orchestration validation checks passed | 123/123 |
| Monitoring stages passed | 14/14 |

## Business Problem

Global development datasets commonly contain multiple
source formats, incomplete observations, historical data
revisions and complex statistical relationships.

These challenges make reliable analytical consumption
difficult without a structured data engineering platform.

This project addresses these challenges through
standardized ingestion, validated transformations,
dimensional modeling, incremental processing and
operational monitoring.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Pipeline development and validation |
| PySpark | Distributed data transformation |
| Apache Spark | Distributed data processing |
| SQL | Analytical querying and serving |
| Databricks | Lakehouse execution environment |
| Delta Lake | Persistent analytical tables and MERGE |
| Unity Catalog | Catalog and schema organization |
| Lakeflow Jobs | Pipeline orchestration and execution |
| Git and GitHub | Source control and documentation |
| Mermaid | Architecture and data model diagrams |

## Data Source

World Bank — World Development Indicators (WDI).

The project uses two source representations:

- Wide-format historical development data
- SDMX-format statistical observations

The data covers economic development, demographics,
healthcare, education, environmental indicators and
energy-related indicators.

## System Architecture

```mermaid
flowchart TD

    A["World Bank WDI Data"]

    B["Bronze - Raw Ingestion"]
    C["Silver - Cleansing and Validation"]
    D["Gold - Dimensional Model"]
    E["Business Analytical Marts"]
    F["SQL Serving Layer"]
    G["Power BI - Future Integration"]

    H["TEST Incremental Processing"]
    I["Pipeline Orchestration"]
    J["Operational Audit Tables"]
    K["Monitoring and Quality Assurance"]

    A --> B --> C --> D --> E --> F --> G

    I --> H
    H --> J
    I --> J
    C --> J
    D --> J
    E --> J

    J --> K
    F --> K

    classDef source fill:#17476d,stroke:#2563eb,color:#fff
    classDef bronze fill:#95552b,stroke:#b87333,color:#fff
    classDef silver fill:#667585,stroke:#94a3b8,color:#fff
    classDef gold fill:#9a701c,stroke:#eab308,color:#fff
    classDef analytics fill:#16665a,stroke:#14b8a6,color:#fff
    classDef operations fill:#7046a1,stroke:#a78bfa,color:#fff

    class A source
    class B bronze
    class C silver
    class D,E gold
    class F,G analytics
    class H,I,J,K operations
```

Detailed architecture documentation:

- [End-to-End Lakehouse Architecture](architecture/lakehouse_architecture.md)
- [Dimensional Data Model and Star Schema](architecture/dimensional_model.md)

## Medallion Architecture

### Bronze Layer

Responsibilities:

- Ingestion of raw Wide and SDMX datasets
- Preservation of source data
- Delta table creation
- Ingestion metadata tracking
- Source reconciliation support

Core tables:

| Table | Records |
|---|---:|
| wdi_wide | 294,460 |
| wdi_sdmx | 9,045,734 |

### Silver Layer

Responsibilities:

- Data cleansing and standardization
- Data type transformation
- Observation validation
- Duplicate and null checks
- Source-to-target reconciliation

Core table:

| Table | Records |
|---|---:|
| wdi_observations | 9,045,734 |

### Gold Layer

Responsibilities:

- Dimensional modeling
- Fact and dimension creation
- Referential integrity validation
- Analytical data mart development
- Business-oriented data transformation

| Table | Records |
|---|---:|
| fact_wdi_observations | 9,045,734 |
| dim_economy | 265 |
| dim_indicator | 1,498 |
| dim_time | 66 |
| dim_statistical_series | 294,460 |
| dim_reference_area | 265 |
| dim_business_kpi | 30 |

## Business Data Marts

Six analytical data marts support development analysis
across multiple business domains.

| Data Mart | Records |
|---|---:|
| Economic Development | 15,455 |
| Population and Demographics | 17,490 |
| Healthcare | 17,210 |
| Education | 11,452 |
| Environment and Energy | 14,275 |
| Global Development | 17,490 |

## SQL Analytical Serving Layer

The project provides five analytical serving views.

| Serving View | Records |
|---|---:|
| vw_global_development_overview | 17,490 |
| vw_global_development_trends | 331,895 |
| vw_annual_kpi_coverage | 1,980 |
| vw_latest_economy_kpis | 6,510 |
| vw_development_performance_score | 88 |

These views support historical analysis, economy
comparison, KPI coverage evaluation and development
performance analysis.

## Incremental Data Processing

The incremental processing framework demonstrates:

- External batch handling
- New record detection
- Historical revision detection
- Delta Lake MERGE operations
- Changed and unchanged record identification
- Pre-merge and post-merge validation
- Idempotent replay testing
- Audit record generation
- Existing table protection

Incremental execution was validated using isolated
TEST-mode processing to protect the baseline lakehouse.

## Pipeline Orchestration

The orchestration framework implements:

- Centralized pipeline configuration
- Parameterized execution
- Unique pipeline run identification
- Source and target readiness validation
- Task dependency management
- Retry and recovery handling
- Controlled failure simulation
- Parent-child execution lineage
- Operational audit reconciliation
- Idempotency validation

The Databricks Lakeflow Job successfully completed
its tested orchestration workflow.

### Latest Successful Job Validation

| Metric | Result |
|---|---|
| Execution date | December 19, 2026 |
| Execution mode | TEST |
| Execution duration | Approximately 11 minutes 34 seconds |
| Validation checks | 123 |
| Passed checks | 123 |
| Failed checks | 0 |
| Protected tables checked | 16 |
| Protected tables changed | 0 |
| Job status | Succeeded |

## Data Quality and Operational Monitoring

The monitoring framework consolidates operational
audit records and performs regression validation
across the lakehouse.

### Monitoring Capabilities

- Audit table availability checks
- Pipeline execution history analysis
- Task failure and retry analysis
- Execution lineage traceability
- Integration health validation
- Consolidated data quality analysis
- Table inventory and row count regression
- Fact table integrity validation
- Referential integrity checks
- Silver-to-Gold reconciliation
- KPI completeness monitoring
- Historical coverage and freshness monitoring
- SQL serving layer regression
- Operational alert classification

### Monitoring Validation Results

| Validation | Result |
|---|---:|
| Consolidated quality audit checks passed | 145/145 |
| Monitoring stages passed | 14/14 |
| Lineage traceability checks passed | 7/7 |
| Core tables validated | 16/16 |
| SQL serving views validated | 5/5 |
| Duplicate fact observations | 0 |
| Null observation identifiers | 0 |
| Null fact observation values | 0 |
| Unmatched dimension keys | 0 |
| Missing or modified Silver-to-Gold records | 0 |
| Unexpected or modified Silver-to-Gold records | 0 |
| Temporary monitoring views created | 6 |
| Operational warnings | 2 |
| Operational failures | 0 |

Overall monitoring status: PASSED WITH WARNINGS.

The orchestration, quality audit and monitoring
measurements represent different validation scopes
and may overlap.

## Data Completeness Analysis

| Metric | Result |
|---|---:|
| Business KPIs | 30 |
| Global development mart records | 17,490 |
| Possible KPI values | 524,700 |
| Available KPI values | 331,895 |
| Missing KPI values | 192,805 |
| Overall KPI coverage | 63.25% |

Missing source KPI values do not automatically
indicate pipeline failures.

Completeness monitoring distinguishes source data
availability from transformation integrity.

## Repository Structure

```text
global-development-lakehouse/
├── .github/workflows/
├── architecture/
│   ├── lakehouse_architecture.md
│   └── dimensional_model.md
├── config/
├── dashboards/
├── docs/
├── monitoring/
├── notebooks/
├── orchestration/
├── sql/
├── src/
├── tests/
├── .gitignore
├── requirements.txt
└── README.md
```

The implemented Databricks notebooks are maintained
under the notebooks directory.

Additional top-level directories provide organizational
scaffolding for documentation and future enhancements.

## Execution Workflow

1. Configure the Databricks workspace and Unity Catalog.
2. Acquire the World Bank Wide and SDMX source datasets.
3. Execute the Bronze ingestion notebook.
4. Execute the Silver transformation notebook.
5. Build the Gold fact and dimension tables.
6. Build the business analytical marts.
7. Create and validate the SQL serving views.
8. Execute the incremental ingestion tests.
9. Run the pipeline orchestration job in TEST mode.
10. Execute the read-only monitoring notebook.
11. Review quality gates, operational findings and reports.

## Engineering Skills Demonstrated

- Distributed data processing with PySpark
- SQL analytical transformation
- Medallion Architecture implementation
- Delta Lake table management
- Fact and dimension modeling
- Business data mart development
- Incremental MERGE processing
- Idempotency and replay validation
- Data reconciliation
- Pipeline orchestration
- Failure isolation and retry recovery
- Operational audit logging
- Data quality assurance
- Regression testing
- Execution lineage monitoring
- Git version control
- Technical architecture documentation

## Current Scope and Limitations

This project is a production-style portfolio implementation
developed and validated in Databricks.

- Full production-wide incremental refresh has not been
  validated.
- Incremental orchestration was tested in isolated TEST mode.
- Complete Databricks job run ID correlation is not
  configured in the custom operational audit records.
- Custom audits do not capture every possible job-level
  failure.
- A production data freshness SLA is not configured.
- Monitoring SQL views are temporary and session-scoped.
- Snapshot regression baselines require review following
  legitimate source data updates.
- Repository scaffolding does not imply a fully implemented
  CI/CD system.

These limitations are documented to distinguish verified
engineering functionality from future production improvements.

## Execution Evidence

The lakehouse implementation has been validated through actual Databricks notebook and job executions.

### Consolidated Data Quality Validation

![Data Quality Validation](docs/evidence/05_consolidated_quality_audit.png)

### Operational Monitoring Quality Gate

![Monitoring Quality Gate](docs/evidence/09_monitoring_quality_gate.png)

[View all 10 execution evidence screenshots](docs/evidence/README.md)

## Technical Documentation

- [Lakehouse Architecture](architecture/lakehouse_architecture.md)
- [Dimensional Model](architecture/dimensional_model.md)
- [Technical Design Document](docs/technical_design.md)
- [Execution and Recovery Runbook](docs/execution_runbook.md)
- [Execution Evidence Gallery](docs/evidence/README.md)


## Future Enhancements

- Production incremental refresh validation
- Automated source update scheduling
- Production freshness SLA and notifications
- Complete Databricks job run correlation
- Persistent operational monitoring datasets
- Automated CI/CD validation
- Cloud-native deployment and infrastructure automation
- - Power BI dashboard integration using validated analytical SQL views

## Author

**Uday Kiran M**

Data Engineering Portfolio Project

GitHub: [udaykiran13122004](https://github.com/udaykiran13122004)

## Acknowledgements

World Bank — World Development Indicators,
the source of the development statistics used
in this project.
