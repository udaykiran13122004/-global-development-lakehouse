# Global Development Intelligence Lakehouse



## Project Overview



An end-to-end, production-style data engineering project designed to transform real-world World Bank development data into reliable, scalable and analytics-ready datasets.



The project aims to implement a modern lakehouse architecture using Python, SQL, PySpark, Databricks and Delta Lake.



## Business Objectives



- Analyze global economic growth and development.

- Compare socioeconomic indicators across countries.

- Identify historical development trends.

- Enable reliable and reproducible analytical reporting.

- Build an automated and maintainable data processing pipeline.



## Data Source



- Provider: World Bank

- Platform: Data360

- Dataset: World Development Indicators (WDI)

- Historical coverage: 1960–2025, subject to indicator availability.

- Source formats: Wide-format data, SDMX CSV and supporting metadata.

- Ingestion methods: Historical batch ingestion and planned REST API integration.



Source: https://data360.worldbank.org/en/dataset/WB\_WDI



## Technology Stack



| Technology | Purpose |

|---|---|

| Python | Data extraction and automation |

| SQL | Transformations and analytics |

| PySpark | Distributed data processing |

| Databricks | Lakehouse development platform |

| Delta Lake | Reliable table storage and transactions |

| Unity Catalog | Data organization and governance |

| Databricks Jobs | Pipeline orchestration |

| Pytest | Automated testing |

| GitHub Actions | Continuous integration |

| Power BI | Business intelligence and visualization |



## Planned Architecture



World Bank Data Sources → Raw Landing → Bronze Layer → Silver Layer → Gold Layer → Business Intelligence



## Planned Engineering Features



- Historical batch ingestion

- REST API ingestion

- Incremental data processing

- Explicit schema enforcement

- Data quality validation

- Duplicate detection

- Historical data revision tracking

- Delta Lake MERGE operations

- Dimensional data modelling

- Spark partition management

- Performance benchmarking

- Pipeline orchestration

- Audit logging and monitoring

- Automated testing

- CI/CD integration



## Project Status



Under active development.



Implementation results, architecture diagrams, data quality metrics, performance benchmarks and dashboard screenshots will be added as development progresses.



## Data Attribution



Data provided by the World Bank through its Data360 platform.



Original datasets are excluded from this repository due to their size. Data usage is subject to the applicable World Bank and dataset-specific licensing terms.


