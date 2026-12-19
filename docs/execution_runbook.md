# Execution and Recovery Runbook

## Global Development Intelligence Lakehouse

## 1. Purpose

This document describes the execution sequence, environment requirements, validation procedures and troubleshooting practices for the lakehouse.

## 2. Environment Requirements

- Databricks workspace
- Compatible serverless or Spark compute
- Python and PySpark
- Spark SQL
- Delta Lake
- Unity Catalog access
- GitHub repository access
- World Bank WDI source datasets

The executing identity requires appropriate permissions to access source volumes, schemas and tables.

## 3. Repository Setup

Clone or connect the GitHub repository to a Databricks Git folder.

Use the main branch to access the documented project implementation.

Pull the latest repository changes before executing or modifying notebooks.

Review notebook configuration and environment-specific paths before execution.

## 4. Catalog and Source Setup

The project uses the following catalog:

`global_development`

Required schemas:

- raw
- bronze
- silver
- gold
- operations

The source volume root is:

`/Volumes/global_development/raw/source_files/`

Upload the required WDI datasets using the source filenames and locations specified in the ingestion notebooks.

Reproducing the documented validation counts requires the same baseline source snapshot.

## 5. Notebook Execution Sequence

Execute the baseline notebooks in dependency order.

| Order | Processing Stage |
|---:|---|
| 1 | Environment and storage setup |
| 2 | Bronze source ingestion |
| 3 | Silver data transformation |
| 4 | Gold dimensional modeling |
| 5 | Business analytical marts |
| 6 | SQL analytical serving layer |
| 7 | Incremental ingestion and validation |
| 8 | Pipeline orchestration |
| 9 | Pipeline monitoring and data quality |

Review the notebook configuration for each stage before starting.

Do not recreate an existing healthy baseline merely to execute monitoring.

## 6. Baseline Validation

Verify that the catalog and expected schemas exist.

```sql
SHOW SCHEMAS IN global_development;
```

Validate the Gold table inventory.

```sql
SHOW TABLES IN global_development.gold;
```

Verify the Silver observation count.

```sql
SELECT COUNT(*) AS observation_count
FROM global_development.silver.wdi_observations;
```

Verify the Gold observation count.

```sql
SELECT COUNT(*) AS observation_count
FROM global_development.gold.fact_wdi_observations;
```

Expected baseline result for both observation tables:

9,045,734 rows.

## 7. Expected Lakehouse Inventory

| Layer | Core Tables |
|---|---:|
| Bronze | 2 |
| Silver | 1 |
| Gold | 13 |
| Total | 16 |

Operational audit tables and isolated testing tables are excluded from this core analytical inventory.

## 8. Incremental Test Execution

Open the notebook:

`06_incremental_wdi_ingestion`

Review the execution parameters.

| Parameter | Test Value |
|---|---|
| execution_mode | TEST |
| allow_main_table_writes | false |
| allow_synthetic_data | true |
| parent_run_id | Empty for standalone execution |

The notebook validates incremental behavior using isolated operational datasets.

TEST mode can write test tables and operational audit records.

It is not equivalent to a completely read-only execution.

Do not bypass the execution guards or enable baseline table writes for controlled testing.

## 9. Orchestration Execution

The orchestration notebook is:

`07_pipeline_orchestration`

The configured Databricks job is:

`wdi_incremental_lakehouse_job`

The orchestration task is:

`orchestrate_wdi_pipeline`

Execution procedure:

1. Open Jobs and Pipelines in Databricks.
2. Open the configured lakehouse job.
3. Review the notebook task and test configuration.
4. Verify that required baseline datasets exist.
5. Trigger a manual job execution.
6. Monitor task execution and notebook output.
7. Review execution audit records and validation results.

The orchestration workflow invokes incremental processing.

A separate standalone incremental execution is not required for every orchestration run.

## 10. Monitoring Execution

Open the notebook:

`08_pipeline_monitoring_and_quality`

Run the notebook after the required baseline and operational audit datasets are available.

Review:

- Pipeline execution history
- Task retry history
- Quality audit results
- Lakehouse table inventory
- Row count regression
- Gold fact quality
- Referential integrity
- Silver-to-Gold reconciliation
- Business KPI completeness
- Historical coverage
- SQL serving layer validation
- Execution lineage
- Operational findings

## 11. Expected Monitoring Results

| Validation | Expected Snapshot Result |
|---|---:|
| Consolidated quality checks passed | 145/145 |
| Core analytical tables validated | 16/16 |
| SQL serving views validated | 5/5 |
| Monitoring stages passed | 14/14 |
| Duplicate fact observations | 0 |
| Null observation identifiers | 0 |
| Null fact observation values | 0 |
| Unmatched dimension keys | 0 |
| Silver-to-Gold discrepancies | 0 |
| Unexpected audited failures | 0 |

The documented final monitoring status is:

PASSED WITH WARNINGS

## 12. Temporary Monitoring Views

The monitoring notebook creates six temporary views:

- monitoring_pipeline_history
- monitoring_task_retries
- monitoring_quality_summary
- monitoring_kpi_completeness
- monitoring_operational_findings
- monitoring_stage_summary

These views exist within the relevant Spark session.

Re-execute the monitoring notebook when a new session requires these views.

## 13. Troubleshooting Guide

| Problem | Investigation |
|---|---|
| Source file not found | Check volume paths, source filenames and permissions |
| Table not found | Verify dependency execution and catalog configuration |
| Schema mismatch | Compare incoming columns with expected notebook schema |
| Duplicate observations | Review source grain and observation identifier logic |
| Row count mismatch | Check source snapshot, filters and transformations |
| Referential integrity failure | Validate dimension keys and fact relationships |
| Incremental failure | Inspect source changes, test tables and MERGE logic |
| Job failure | Review task output, notebook exceptions and execution audits |
| Monitoring assertion failure | Identify the failed validation stage before retrying |
| API ingestion failure | Check endpoint availability and response structure |

Never resolve a validation failure by blindly removing assertions or modifying expected values.

## 14. Failure Recovery

When a pipeline execution fails:

1. Identify the failing task and exception.
2. Review available execution audit records.
3. Determine whether the failure is caused by source data, configuration or transformation logic.
4. Inspect the affected tables for unintended changes.
5. Correct the underlying problem.
6. Re-execute the appropriate isolated test or job task.
7. Validate downstream consistency.
8. Re-run operational monitoring.
9. Document the recovery result.

Do not delete audit history to hide previously failed executions.

Controlled failure records are retained as evidence of resilience testing.

## 15. Known Operational Warnings

### Databricks Job Run Correlation

The validated snapshot contains 12 audit records without a Databricks job run identifier.

These records require improved job execution metadata correlation.

### Data Freshness SLA

Bronze ingestion was eight calendar days old at the documented monitoring execution.

A production freshness SLA has not been configured.

These findings are reported as warnings rather than unexpected pipeline failures.

## 16. Validation Boundaries

The documented row counts and quality expectations correspond to the validated historical snapshot.

Future legitimate source changes may require a reviewed baseline update.

This runbook describes a production-style portfolio implementation and does not claim that all production deployment, scheduling or disaster recovery procedures have been implemented.

## 17. Related Documentation

- [Project README](../README.md)
- [Lakehouse Architecture](../architecture/lakehouse_architecture.md)
- [Dimensional Model](../architecture/dimensional_model.md)
- [Technical Design](technical_design.md)
