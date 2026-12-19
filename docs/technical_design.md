# Technical Design Document

## Global Development Intelligence Lakehouse

## 1. Engineering Objective

The platform transforms World Bank World Development Indicators into reliable, structured and analytics-ready datasets using a production-style lakehouse architecture.

The design separates raw ingestion, validated transformations, dimensional modeling, business consumption and operational monitoring.

## 2. Design Principles

- Separation of responsibilities across Bronze, Silver and Gold layers
- Preservation of raw source data
- Deterministic observation identifiers
- Explicit data quality validation
- Incremental processing using Delta MERGE
- Idempotency and replay validation
- Execution lineage and auditability
- Isolation of controlled testing from baseline analytical tables
- Reproducible snapshot regression testing

## 3. Storage Architecture

The lakehouse uses Unity Catalog for logical organization and Delta Lake for persistent analytical tables.

| Schema | Responsibility |
|---|---|
| raw | Source file storage |
| bronze | Raw structured ingestion |
| silver | Validated observations |
| gold | Dimensional models, business marts and analytical serving |
| operations | Execution audits and isolated incremental testing |

Source files are organized under the Unity Catalog volume:

`/Volumes/global_development/raw/source_files/`

## 4. Source Ingestion Design

The baseline platform processes World Bank WDI data in wide-format and SDMX-format representations.

| Metric | Snapshot Value |
|---|---:|
| Uncompressed source size | Approximately 4.1 GB |
| Statistical series | 294,460 |
| Reference areas | 265 |
| Development indicators | 1,498 |
| Historical years | 66 |
| Validated observations | 9,045,734 |

The wide-format and SDMX representations are reconciled rather than combined as independent observations, preventing duplication of equivalent source data.

## 5. Medallion Architecture

### Bronze Layer

- Preserves structured source records.
- Retains source attributes required for downstream transformation.
- Supports ingestion metadata and source reconciliation.

### Silver Layer

- Standardizes observation attributes.
- Validates observation identifiers.
- Checks uniqueness and required values.
- Produces a consistent observation-level dataset.

### Gold Layer

- Implements analytical dimensional modeling.
- Separates descriptive dimensions from measurable observations.
- Supports business-specific analytical marts.
- Exposes validated analytical SQL views.

## 6. Dimensional Modeling

The central fact table is `fact_wdi_observations`.

The logical analytical dimensions are:

- dim_economy
- dim_indicator
- dim_time
- dim_statistical_series

The observation identifier represents the logical primary key.

Foreign key relationships include:

- economy_key
- indicator_key
- time_key
- series_key

Referential integrity is validated through explicit data quality checks.

See [Dimensional Model](../architecture/dimensional_model.md) for the logical star schema.

## 7. Business Analytical Layer

The Gold layer contains six business marts covering:

- Economic development
- Population and demographics
- Healthcare
- Education
- Environment and energy
- Global development

The global development mart contains 17,490 reference-area and year combinations and supports 30 business KPIs.

| KPI Completeness Metric | Result |
|---|---:|
| Possible KPI values | 524,700 |
| Available KPI values | 331,895 |
| Missing KPI values | 192,805 |
| Overall coverage | 63.25% |

Missing historical KPI values are not automatically treated as pipeline failures.

Data availability and engineering correctness are evaluated separately.

## 8. Incremental Processing

Incremental processing is implemented using Delta Lake MERGE operations.

The processing strategy distinguishes:

- Newly arriving observations
- Previously existing observations
- Modified historical observations
- Unchanged observations

Matched records are updated when relevant values change.

Unmatched incoming observations are inserted.

Unchanged records are preserved.

Replay validation checks that repeated processing does not introduce unintended changes or duplicate observations.

## 9. Controlled Downstream Refresh

An isolated downstream refresh scenario validates changes across selected analytical dependencies.

The scenario includes:

- A historical observation revision
- An unchanged observation
- A synthetic new-year observation

| Metric | Result |
|---|---:|
| Baseline observations | 26 |
| Incoming observations | 3 |
| Inserted observations | 1 |
| Updated observations | 1 |
| Final observations | 27 |
| Consolidated downstream quality checks | 76 |

The synthetic 2026 observation exists for controlled testing and is not presented as an official World Bank observation.

The scenario validates selected Silver and Gold dependencies without modifying their corresponding baseline tables.

## 10. External Source Integration

The project includes an external ingestion test using the World Bank Data360 API.

The integration validates an annual GDP series for India.

Responsibilities include:

- External API ingestion
- Raw response preservation
- Source normalization
- Change detection
- Conditional incremental processing
- Downstream validation

External source availability and future API behavior remain external dependencies.

## 11. Pipeline Orchestration

The orchestration layer coordinates incremental execution and operational validation.

It captures:

- Pipeline run identifiers
- Parent-child execution relationships
- Task execution attempts
- Retry outcomes
- Controlled failure handling
- Downstream execution safeguards

Controlled failure scenarios validate that downstream processing does not incorrectly proceed after terminal upstream failures.

The orchestration milestone completed 123 out of 123 validation checks.

## 12. Data Quality Strategy

Data quality validation includes:

- Duplicate detection
- Required-value validation
- Referential integrity
- Source-to-target reconciliation
- Row count regression
- Incremental replay validation
- Business mart consistency
- Audit integrity
- Execution lineage validation

The latest consolidated quality audit produced the following results:

| Quality Layer | Passed Checks |
|---|---:|
| Silver | 10 |
| Gold | 34 |
| Business marts | 60 |
| Incremental | 32 |
| External ingestion | 9 |
| Total | 145 |

All 145 checks passed for the validated snapshot.

## 13. Operational Monitoring

The monitoring notebook evaluates existing lakehouse tables, analytical views and operational audit records.

Monitoring responsibilities include:

- Pipeline execution history
- Task retry analysis
- Audit availability
- Quality audit consolidation
- Historical data coverage
- Business KPI completeness
- Data freshness
- Execution lineage
- Operational warnings

| Monitoring Metric | Result |
|---|---:|
| Monitoring stages | 14 |
| Passed stages | 14 |
| Failed stages | 0 |
| Temporary monitoring views | 6 |
| Operational warnings | 2 |
| Operational failures | 0 |

Final monitoring status: PASSED WITH WARNINGS.

## 14. Testing and Safety Boundaries

Incremental processing and orchestration were validated primarily through isolated TEST-mode executions.

The baseline analytical snapshot is protected from controlled synthetic modifications.

Temporary monitoring views are session-scoped and are not persistent monitoring tables.

Fixed snapshot expectations must be reviewed when legitimate source updates change the baseline dataset.

## 15. Current Limitations

- Production-wide incremental refresh has not been fully validated.
- Automated source update scheduling remains a future enhancement.
- Production data freshness SLAs are not configured.
- Some audit records lack Databricks job run correlation.
- Persistent monitoring datasets remain a future enhancement.
- Automated CI/CD validation is not yet implemented.
- Cross-table transactional recovery requires further development.

## 16. Design Conclusion

The platform demonstrates an end-to-end data engineering implementation combining large-scale ingestion, distributed transformations, dimensional modeling, analytical consumption, incremental processing, execution orchestration and operational monitoring.

Its production-style design is supported by measured validation results and clearly documented testing boundaries.
