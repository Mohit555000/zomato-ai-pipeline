# Zomato AI Data Pipeline

An end-to-end data engineering project. Raw Zomato-style CSVs in S3 are loaded into
Snowflake, modeled with dbt, orchestrated daily by Airflow, and enriched with LLM-based
review analysis. Two small Streamlit apps sit on top: a text-to-SQL assistant and a chat
over customer reviews.

## Architecture

See [docs/architecture.md](docs/architecture.md) for the architecture diagram.

## Tech stack

| Layer | Tools |
|---|---|
| Storage | AWS S3 (raw CSV files) |
| Warehouse | Snowflake (storage integration, external stage, COPY INTO) |
| Transformation | dbt (Snowflake adapter) |
| Orchestration | Apache Airflow 3 on Docker Compose |
| AI enrichment | Gemini, called through its OpenAI-compatible API |
| Apps | Streamlit |

## Data layers

| Layer | Schema | Contents |
|---|---|---|
| Raw | `RAW` | 7 tables loaded from S3: restaurants, users, food, menu, orders, order_items, reviews |
| Staging | `STAGING` | 7 views that clean types, rename columns and filter bad rows |
| Marts | `MARTS` | 4 dimensions (customer, restaurants, food, date), 2 facts (`fct_orders`, `fact_order_items`, both incremental) and 4 marts (daily city revenue, delivery SLA, restaurant performance, review insights) |
| AI | `AI` | `REVIEW_ENRICHED`: sentiment, topic and key issue per review |

The `zomato_batch` DAG runs daily: load raw files, `dbt build` the core models, enrich
new reviews, then `dbt build` the AI mart. The project has 16 dbt tests.

## Screenshots

**dbt lineage**

![dbt lineage](docs/images/lineage.png)

**Airflow DAG run**

![Airflow DAG run](docs/images/airflow_dag_run.png)

**Snowflake objects and row counts**

![Snowflake objects](docs/images/snowflake_objects.png)
![Row counts](docs/images/row_counts.png)

**AI-enriched review insights**

![Review insights](docs/images/review_insights.png)

**Text-to-SQL app**

![Text-to-SQL](docs/images/text_to_sql.png)

**Review chat app**

![Review chat](docs/images/rag_chat.png)

A sample of the enriched review output is in
[docs/sample_outputs/review_enriched.csv](docs/sample_outputs/review_enriched.csv).

## Setup

1. Create a Snowflake account and run the scripts in `snowflake/` in order (01 to 05). Replace the S3 bucket and IAM role placeholders in `02` and `03` with your own.
2. Copy `airflow/.env.example` to `airflow/.env` and `ai/.env.example` to `ai/.env`, then fill in your values.
3. Load the variables and check the dbt connection:
   ```
   set -a; source airflow/.env; set +a
   cd zomato && dbt debug
   ```
4. Build the models and run the tests: `dbt build`.
5. Start Airflow: `cd airflow && docker compose up -d --build`, then open
   http://localhost:8080 and trigger the `zomato_batch` DAG.
6. Run an app: `streamlit run ai/text_to_sql.py` or `streamlit run ai/rag_chat.py`.

## Limitations and next steps

- Incremental models filter on the latest `order_timestamp`, so late-arriving or corrected orders are not picked up.
- The enrichment script classifies 5 reviews per run, to stay within API limits.
- The text-to-SQL app relies on a hand-written schema description and a keyword safety check.
- Tests cover staging and `fct_orders`. Dimensions and marts need more coverage.
- Planned: deploy on AWS (S3, Athena, scheduled containers) instead of a local Airflow.
