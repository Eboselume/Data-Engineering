# Data Engineering Projects

Hi, I'm Eboselume, a junior data engineer based in London. This repository collects
my data engineering projects: pipelines, data models and automation, built with
Python, SQL and cloud tools.

## Skills shown
- **Pipelines:** ETL/ELT, REST API ingestion, scheduled and idempotent loads
- **Modelling:** star schema, dimensional modelling, SQL
- **Tools:** Python, SQL, Snowflake, [dbt], [Airflow], [Docker], [PySpark]
- **Cloud:** AWS (S3, Lambda, Athena), Azure (Blob Storage)

## Projects

| Project | What it does | Tools |
| --- | --- | --- |
| [Instacart Data Warehouse](https://github.com/Eboselume/Data-Engineering/tree/main/InstaCart_Market) | Loads ~30M rows into Snowflake and builds a star schema with analytical queries | Snowflake, SQL, [dbt], [Airflow] |

## Each project includes
- A README with the problem, architecture diagram and design decisions
- Clear instructions to run it
- Results: row counts, run times and tests
- No credentials. Secrets go in a local `.env` file, which is never committed

## How I work
- Declare the grain and the data model before writing SQL
- Make loads safe to re-run (idempotent)
- Add data-quality checks to every pipeline
- Document decisions so another engineer can reproduce the work

## Contact
[LinkedIn](https://www.linkedin.com/in/eboselume-enahoro-4703a8200) · [Email](Lumecoll2017@gmail.com)
