# ml-ai-engineering — a Claude Skill for production ML/MLOps/AI engineering

A [Claude Skill](https://support.claude.com/en/articles/12512180-getting-started-with-skills)
that makes Claude reason like a senior ML engineer, MLOps engineer, AI
engineer, software architect, and SRE — and default to systems that survive
production, not notebooks that demo well.

> A model in a notebook is not a product. A product has version control, tests,
> logging, a deployment path, monitoring, and a README another engineer can
> follow. This skill pushes every answer toward that bar.

## What it does

When Claude has this skill, ML/AI questions get answers grounded in production
engineering practice instead of tutorial defaults:

- **Recommends production-ready solutions**, and names what it's skipping if you
  ask for a prototype.
- **Picks the simplest design that meets the requirements** — every moving part
  has to be justified by a stated requirement (scale, latency, availability,
  compliance).
- **Leads with trade-offs and risks** — the alternatives, why they lost, and the
  top failure modes (drift, train/serve skew, data leakage, cost blowup, prompt
  injection) *before* the implementation.
- **Stays current.** Ships a 2026 stack-currency reference and is instructed to
  web-search before naming specific model checkpoints or library versions — so
  it won't build on deprecated defaults (e.g. AutoGen v0.2, `gym`, TF-only
  tutorials).

## How it's built (progressive disclosure)

The core `SKILL.md` is deliberately lean (~130 lines) — it carries the
senior-engineer *behavior* and a routing table. Deep domain knowledge lives in
reference files that Claude loads **only when relevant**, so context stays
focused:

```
skill/
├── SKILL.md                        # behavior, workflow, routing table
├── references/
│   ├── mlops.md                    # maturity model, pipelines, CI/CD/CT/CM,
│   │                               # deploy patterns, registry, feature stores,
│   │                               # drift & monitoring, incident playbook
│   ├── llm-engineering.md          # RAG, agents, prompting/DSPy, evals,
│   │                               # vLLM serving, quantization, guardrails
│   ├── ml-modeling.md              # features, training, HPO, metrics,
│   │                               # leakage, imbalance, time series, RL
│   ├── infrastructure.md           # Docker, K8s, Helm, Terraform, CI,
│   │                               # cloud mapping, GPUs, cost
│   ├── data-engineering.md         # Spark, dbt, lakehouse, Kafka,
│   │                               # orchestration, data quality
│   ├── security.md                 # secrets, IAM, supply chain, prompt
│   │                               # injection, privacy, GDPR/HIPAA/AI-Act
│   └── stack-2026.md               # current defaults vs outdated choices
└── assets/
    ├── solution-design-template.md # 15-section design-doc skeleton
    ├── project-structure.md        # production ML repo layout
    ├── ci-ml.yml                   # GitHub Actions pipeline for ML
    └── Dockerfile.ml-serving       # hardened multi-stage serving image
```

## Coverage

ML engineering · MLOps · AI/LLM engineering (RAG, agents, MCP, evals) · cloud
infrastructure (AWS/GCP/Azure, Kubernetes, Terraform) · data engineering
(Spark, dbt, Kafka, lakehouse) · ML security & compliance. Anchored on the
Google MLOps maturity model, cloud well-architected guidance, Twelve-Factor,
OWASP AI Security, and the NIST AI RMF.

## Install

**Claude.ai / Claude apps** — download
[`ml-ai-engineering.skill`](./ml-ai-engineering.skill) from the latest
[release](../../releases) and click **Save skill** on the file card (requires
skills to be enabled for your account/org).

**Build it yourself** from source:

```bash
git clone https://github.com/<your-username>/ml-ai-engineering.git
cd ml-ai-engineering
zip -r ml-ai-engineering.skill skill   # or use the skill-creator packager
```

## Usage

Just ask ML/AI questions — the skill triggers on the work, not on a keyword.
It's written to activate even when you don't say "MLOps":

- "Design a fraud-detection serving architecture with a 50 ms p95 budget."
- "My model's predictions got worse this week — where do I start?"
- "Build an evaluated RAG system over our internal docs."
- "Speed up my LLM inference and cut GPU cost."
- "Review this training script." *(watch it catch data leakage)*

## Contributing

The `stack-2026.md` file decays by design — PRs that update current defaults
(model families, library majors, tooling) are especially welcome. Keep
`SKILL.md` lean; put depth in `references/`.

## License

MIT — see [LICENSE](./LICENSE).

---

*Built with the Anthropic skill-creator workflow. Not affiliated with or
endorsed by Anthropic.*
