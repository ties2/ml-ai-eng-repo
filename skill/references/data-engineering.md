# Data Engineering Reference

Contents: engine selection · Spark · dbt · lakehouse formats · warehouses ·
orchestration · streaming/Kafka · data quality · pipeline patterns for ML.

## Engine selection — size honestly first

| Data size | Default |
|---|---|
| Fits in RAM (≤ ~10 GB) | pandas or Polars (Polars for speed) |
| Single beefy machine (≤ ~1 TB) | DuckDB / Polars — shockingly far, zero cluster ops |
| Beyond, or already on a cluster/lakehouse | Spark (PySpark) |

"Pandas-only for big data" and "Spark for 2 GB" are equal-and-opposite
mistakes. DuckDB locally + the warehouse in prod covers most teams.

## Spark (PySpark)

Use DataFrame API + built-in functions; UDFs are the slow path (if needed,
pandas_udf/Arrow). Performance basics: filter/project early, broadcast small
join sides, watch skewed keys (salting), avoid `collect()` on big data,
sensible partitioning (target ~128MB–1GB files; too many small files kills
readers). Prefer running on the platform you already have (Databricks, EMR,
Dataproc) over self-managing clusters. For ML: Spark prepares features at
scale; training usually happens in a single-node framework on the prepared
output unless data truly demands distributed training.

## dbt — transformations as software

dbt brings SQL transformations under engineering discipline: version control,
tests (`not_null`, `unique`, `accepted_values`, relationships, custom),
documentation, and a lineage graph. Layer models: staging (1:1 with sources,
renaming/typing) → intermediate → marts (consumption/feature tables). ML fit:
the offline feature tables that feed training are dbt models — tested,
documented, time-travelable. dbt-duckdb for local/dev, dbt on
BigQuery/Snowflake/Redshift/Databricks in prod.

## Lakehouse table formats

Delta Lake and Apache Iceberg give object storage ACID transactions, schema
evolution/enforcement, and **time travel** — which doubles as data versioning
for ML (record the snapshot ID in the training run). Delta if in the
Databricks orbit; Iceberg as the increasingly-neutral multi-engine standard.
Parquet remains the file format under both.

## Warehouses

BigQuery (GCP, serverless), Snowflake (multi-cloud), Redshift (AWS-native).
For ML they are the offline feature store substrate and batch-scoring sink.
Cost discipline: partition + cluster tables, avoid SELECT *, monitor slots/
credits per pipeline.

## Orchestration

- **Airflow** — the incumbent; huge ecosystem; DAGs in Python; fine for
  scheduled batch. Managed: MWAA / Cloud Composer / Astronomer.
- **Dagster** — asset-centric (declare tables/models/files as assets with
  lineage); best DX for data+ML platforms today; strong typing and testing.
- **Prefect** — lightweight, Pythonic flows; quick to adopt for smaller teams.
- Rule: the orchestrator triggers and monitors; heavy compute runs elsewhere
  (Spark job, k8s Job, training service). Retries, idempotency, and backfill
  strategy are design requirements, not afterthoughts — every task must be
  safe to run twice.

## Streaming / Kafka

Kafka (or managed: MSK, Confluent; Redpanda as a lighter-ops alternative) for
event streams. ML uses: real-time feature computation (windowed aggregates →
online store), inference-request logging, snapshotting topics into versioned
training datasets. Processing: Kafka Streams/Flink for true streaming; Spark
Structured Streaming when Spark is already the platform; start with
micro-batches unless latency requirements say otherwise. Design concerns:
exactly-once vs at-least-once (idempotent consumers make at-least-once fine),
schema registry (Avro/Protobuf) so producers can't silently break consumers,
consumer lag monitoring.

## Data quality & contracts

Two enforcement points: **at ingestion** (schema registry / contracts with
producing teams) and **in-pipeline** (Great Expectations or pandera suites,
dbt tests). Minimum checks on any ML input table: schema/dtypes, null rates,
value ranges, row-count deltas vs history, freshness, key uniqueness,
distribution drift vs reference. Fail loudly and stop training on contract
violations — a silently-degraded dataset produces a confidently-wrong model.

## Pipeline patterns for ML

- **Point-in-time joins** for training sets: features as-of the label
  timestamp, never "latest" (leakage). This is the core reason feature
  stores exist; without one, write the as-of join carefully and test it.
- **Backfill-safe** design: parameterize by execution date; partitions
  overwrite idempotently.
- **Snapshot for training**: training reads an immutable snapshot (Iceberg/
  Delta snapshot ID or a frozen extract), never a live table.
- Medallion layering (bronze raw / silver cleaned / gold features) maps
  cleanly onto dbt layers and keeps reprocessing tractable.
