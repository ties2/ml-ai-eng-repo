# Current Stack Defaults (last reviewed: mid-2026)

This file decays. For anything version-specific (model checkpoints, library
majors, "best small model"), verify with a web search before recommending —
the *categories* below are stable, the specific leaders rotate every few
months.

## Defaults vs outdated — quick table

| Area | Build on (2026 default) | Avoid / outdated |
|---|---|---|
| DL framework | PyTorch (the hiring + ecosystem default) | starting new work in TF1-style code; TF only if the shop demands it |
| Tabular | LightGBM / XGBoost / CatBoost | deep learning on tabular without evidence |
| Fine-tuning | transformers + peft (LoRA/QLoRA) + accelerate/TRL on small open models (Qwen/Gemma/Phi/Mistral families — check current versions) | full fine-tunes by default; old TF-only tutorials |
| Alignment | DPO via TRL | hand-rolled RLHF/PPO as a first choice |
| NLP eval | lm-evaluation-harness + task metrics; RAGAS for RAG | hand-rolled eval only; benchmark numbers without contamination checks |
| RAG | LlamaIndex or LangChain (pick one) + Qdrant/pgvector + reranker + RAGAS | RAG with no evaluation; exotic vector DBs before pgvector is outgrown |
| Agents | LangGraph (production), CrewAI (prototyping), MCP for tools | **AutoGen v0.2 as primary — maintenance mode since early 2026** (AG2 = community fork, Microsoft Agent Framework = successor; know the lineage) |
| Prompting | DSPy for optimization; instructor / Pydantic AI for typed outputs | manual prompt fiddling with no eval set; regex-parsing free text |
| LLM serving | vLLM (default), TGI, TensorRT-LLM (max perf), Ollama/llama.cpp (local/edge) | raw transformers.generate() behind Flask in prod |
| Quantization | GGUF Q4_K_M (CPU/edge) · AWQ/GPTQ INT4 (GPU serving) · FP8 (H100+) · QLoRA (cheap tuning) | FP16-only with no benchmarking |
| Speech | faster-whisper + pyannote.audio diarization | vanilla Whisper, no diarization, no batching |
| RL | Gymnasium + Stable-Baselines3; TRL for DPO | deprecated `gym` package |
| Data engines | Polars/DuckDB single-node; PySpark at cluster scale; dbt for SQL transforms | pandas-only for "big" data; Spark for data that fits in RAM |
| Orchestration | Dagster (best DX) or Airflow (incumbent); Prefect (lightweight) | cron chains with no retries/lineage for multi-step ML |
| Table formats | Iceberg (neutral) / Delta (Databricks orbit) | ad-hoc Parquet folders with no versioning for training data |
| Experiment tracking | MLflow (self-host default) / W&B (managed) | spreadsheets, filenames-as-versioning |
| ML monitoring | Evidently (OSS), Arize/WhyLabs (managed) + Prometheus/Grafana + OpenTelemetry | no drift monitoring; logs-only "monitoring" |
| K8s serving | Deployment+HPA+probes, KServe when serving-native features earn it; Helm charts; ArgoCD GitOps | single container, no autoscaling, kubectl-apply-from-laptop |
| Vector search | pgvector (Postgres present, moderate scale) → Qdrant/managed at scale | picking a vector DB before chunking/reranking are right |

## Notes that change decisions

- **Model checkpoints rotate fast.** "Best ~4B open model" has changed
  several times since 2024 (Qwen3, Gemma 3, Phi-4-mini generation as of last
  review). Always search before naming one in a deliverable.
- **Kubernetes remains the most-requested MLOps tool** in postings; PyTorch
  ~40% of framework mentions; vector DBs rising on RAG demand. Portfolio and
  hiring advice should weight these.
- **MCP is the de-facto tool-connectivity protocol** — prefer it over bespoke
  plugin systems for agent tools.
- Cloud LLM platforms consolidate around Bedrock (AWS), Vertex/Gemini (GCP),
  Azure OpenAI/AI Foundry — recommend within the user's existing cloud.
