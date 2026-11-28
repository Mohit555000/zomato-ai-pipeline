# Architecture

```mermaid
flowchart LR
  S3[S3 CSV files] --> STG[Snowflake external stage]
  STG -->|COPY INTO| RAW[RAW tables]
  RAW --> STAGING[dbt staging views]
  STAGING --> MARTS[dbt marts]
  RAW -->|reviews not yet enriched| LLM[Gemini enrichment script]
  LLM --> AI[AI.REVIEW_ENRICHED]
  AI --> INSIGHTS[mart_review_insights]
  STAGING --> INSIGHTS
  MARTS --> T2S[Text-to-SQL app]
  STAGING --> RAG[Review chat app]
  AIRFLOW[Airflow daily DAG] -.orchestrates.-> STG
  AIRFLOW -.-> STAGING
  AIRFLOW -.-> LLM
```
