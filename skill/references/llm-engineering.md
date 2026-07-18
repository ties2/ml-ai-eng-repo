# LLM / AI Engineering Reference

Contents: build-vs-buy ladder · RAG · agents · prompt & context engineering ·
structured outputs · evals · serving & inference optimization · quantization ·
fine-tuning · guardrails & safety · memory · speech/multimodal.

## The ladder (climb only as far as requirements force you)

prompting → prompt + few-shot → RAG → tool use / agents → fine-tuning →
continued pretraining. Each rung adds cost and failure modes. Fine-tuning is
for *behavior/format/domain-style*; RAG is for *knowledge* — do not fine-tune
to inject facts that change.

## RAG

Baseline that works: sensible chunking (by structure — headings/paragraphs —
~300–800 tokens, 10–15% overlap) → embedding model (check current MTEB
leaders; bge/gte families are solid open defaults) → vector DB → top-k → LLM
with citations.

Production upgrades, in order of typical ROI:
1. **Hybrid search** (BM25 + vector, reciprocal-rank fusion) — lexical catches
   IDs, names, codes that embeddings miss.
2. **Reranker** (cross-encoder, e.g. bge-reranker) over top-50 → top-5.
   Biggest single quality jump for most corpora.
3. **Metadata filtering** (tenant, date, doctype) *before* similarity.
4. Query rewriting / multi-query; parent-document retrieval (search small,
   feed big); agentic RAG (model decides when/what to retrieve) only when
   single-shot retrieval demonstrably fails.

Vector DB choice: **pgvector** when Postgres is already there and scale is
moderate (millions of vectors) — one less system; **Qdrant** (OSS,
filter-heavy, fast) or a managed service at larger scale. The DB matters less
than chunking + reranking quality.

**Evaluate or it doesn't exist**: RAGAS metrics — faithfulness (answer
grounded in retrieved context), answer relevance, context precision/recall —
on a curated question set, tracked per change (chunking, reranker, k). Add
retrieval-only metrics (hit rate, MRR) to debug where failures come from.

## Agents

- **LangGraph** — production default: explicit graph, state, checkpointing,
  human-in-the-loop interrupts, streaming. Use for anything beyond a single
  tool-call loop.
- **CrewAI** — fastest prototyping of role-based crews; less control.
- **AutoGen is in maintenance mode** (Microsoft, early 2026). Its lineage:
  AG2 = community fork; Microsoft Agent Framework (MAF) = official successor.
  Don't start new projects on AutoGen v0.2; know the lineage for interviews.
- **MCP (Model Context Protocol)** — the standard for tool/data connectivity;
  prefer exposing internal tools as MCP servers over bespoke plugins.

Design rules: give an agent the *fewest* tools that solve the task (tool
confusion scales with count); write tool descriptions like API docs for a
junior engineer; cap iterations and budget; checkpoint state so long runs are
resumable; add human approval gates before irreversible actions (writes,
sends, purchases); log full traces (LangSmith/Langfuse/OpenTelemetry GenAI
conventions). Multi-agent only when a single agent with good tools
demonstrably fails — most "multi-agent" needs are one agent + subroutines.

## Prompt & context engineering

- Treat prompts as versioned artifacts with evals, not vibes. Store in git,
  test on a labeled set, review diffs like code.
- Structure: role/task → constraints → few-shot examples (highest-leverage
  lever) → input → output format. Put instructions near the end for long
  contexts; use delimiters/XML tags for sections.
- **DSPy** when you want prompts *compiled*: define signatures + metric, let
  the optimizer search instructions/few-shots against your eval set. It turns
  prompt tuning into a measurable build step — use it when you have (or can
  make) ≥50 labeled examples.
- Context engineering = what goes in the window: retrieval results, tool
  outputs, memory, history summarization. Budget tokens per section; trim
  history with rolling summaries; put stable instructions in system,
  volatile data in user turns (prompt-cache friendly).

## Structured outputs

Never regex free text in production. Options: provider-native structured
output/JSON schema modes → **instructor** or **Pydantic AI** (Pydantic-
validated, retries on validation error) → constrained decoding (outlines/
vLLM guided decoding) for open models. Define the schema first; validate at
the boundary; measure schema-valid rate as an eval metric.

## Evals (the discipline that separates demos from products)

- Build a golden set (50–500 cases) from real traffic + curated edge cases,
  before optimizing anything.
- Metric types: exact/programmatic checks (schema validity, contains-answer,
  code passes tests) > LLM-as-judge (calibrate against human labels on a
  sample; use pairwise comparison for subjective quality) > human review
  (reserve for calibration and high-stakes).
- Academic harnesses: lm-evaluation-harness for standard benchmarks
  (GLUE/SQuAD/MMLU-style) when comparing base models; RAGAS for RAG; your
  golden set for the actual product. Watch for contamination/leakage when a
  benchmark number looks too good.
- Run evals in CI on every prompt/model/retrieval change; track in an
  experiment tracker. Regression without an eval run is a production incident
  you scheduled.

## Serving & inference optimization

- **vLLM** — default self-hosted LLM server: PagedAttention, continuous
  batching, OpenAI-compatible API, tensor parallelism. TGI is the HF-native
  alternative; TensorRT-LLM squeezes max perf on NVIDIA at higher build cost;
  **Ollama/llama.cpp** for local/CPU/edge.
- Levers, in order: right-size the model (small model + RAG/fine-tune often
  beats big model) → quantization → batching (continuous for chat, static for
  offline) → KV-cache reuse / prompt caching (huge for shared system prompts)
  → speculative decoding → distillation.
- Report latency as TTFT + tokens/sec, p50/p95 under realistic concurrency.
  Autoscale on queue depth / in-flight requests, not CPU.

## Quantization — which, when

| Method | Runtime | Hardware | Use |
|---|---|---|---|
| GGUF (Q4_K_M sweet spot) | llama.cpp/Ollama | CPU + consumer GPU | local, edge, cheap serving |
| AWQ / GPTQ INT4 | vLLM | server GPU | production GPU serving, ~4× VRAM cut |
| FP8 | vLLM/TensorRT on H100+ | new GPUs | near-lossless throughput boost |
| QLoRA (bnb 4-bit base) | training-time | any GPU | fine-tune big models cheaply |

Always benchmark quality (your eval set) alongside tokens/sec and VRAM —
report the trade-off, not just the speedup.

## Fine-tuning

Default recipe: small open model (check current leaders — Qwen/Gemma/Phi/
Mistral families) + **LoRA/PEFT** via `transformers` + `peft` + `accelerate`
(TRL's SFTTrainer streamlines it). QLoRA when VRAM-bound. Full fine-tune only
with strong reasons and infra. Preference alignment: **DPO** (via TRL) is the
practical default over full RLHF/PPO. Ship with a model card, eval-before/
after table, and the exact data recipe. Publish internal models to a private
HF hub or registry with lineage like any other model version.

## Guardrails & safety

Layered: input validation (injection heuristics, length, topic filters) →
constrained tools & least-privilege credentials (the model can only do what
its tools allow) → output validation (schema, PII scan, moderation) → human
gates for consequential actions → full audit logging. Prompt-injection
defenses in `security.md` — read it for anything that touches untrusted
content (web pages, user docs, email). Follow OWASP LLM Top 10.

## Memory

Short-term = conversation window (summarize/trim). Long-term = store facts/
preferences outside the model: vector store or structured profile updated by
the agent, retrieved per session. Reflection/summary memories beat raw-log
replay. Don't fine-tune to "remember" users.

## Speech & multimodal

ASR: **faster-whisper** (CTranslate2) over vanilla Whisper — several× faster,
same quality. Speaker diarization: **pyannote.audio**; align segments to
words, then downstream NLP (summarization, action items). Real-time: chunked
streaming ASR. TTS/vision: check stack-2026.md and search — this corner moves
monthly.
