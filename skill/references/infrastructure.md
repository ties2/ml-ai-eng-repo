# Infrastructure Reference

Contents: containers · Kubernetes for ML · Helm · IaC · CI systems · cloud
service mapping · GPU infra · cost engineering.

## Docker for ML

- Multi-stage builds: builder stage installs/compiles, runtime stage copies
  only what's needed. Pin base images by digest for prod.
- Slim > alpine for Python (musl breaks wheels). Official CUDA runtime images
  for GPU; match CUDA ↔ framework version explicitly.
- Model weights: bake into the image only if small and immutable; otherwise
  pull from registry/object storage at startup (init container or entrypoint)
  so image ≠ model version and rollout is cheap.
- Non-root user, `PYTHONDONTWRITEBYTECODE=1`, healthcheck endpoint, .dockerignore
  (esp. data/, .git). See `assets/Dockerfile.ml-serving`.

## Kubernetes for ML serving (the #1 requested MLOps competency)

Minimum production deployment: Deployment + Service + HPA + probes + resource
requests/limits + PodDisruptionBudget.

- **Probes**: liveness = process alive; readiness = model loaded and warm
  (don't route traffic to a pod still loading 10GB of weights); startup probe
  for slow loads instead of long initialDelay.
- **HPA**: scale online model servers on RPS/queue depth/in-flight requests
  (custom metrics via Prometheus adapter or KEDA), not CPU — GPU inference
  saturates before CPU does. Set sane min/max; test scale-down doesn't kill
  in-flight requests (preStop + graceful shutdown).
- **Resources**: always set requests/limits; GPUs via `nvidia.com/gpu` limits
  + device plugin; use node selectors/taints to keep GPU nodes for GPU work.
- **KServe** when you want serving-native CRDs (canary %, scale-to-zero,
  transformers/explainers); raw Deployments + Istio/ingress weights when the
  team already runs vanilla k8s and wants fewer abstractions.
- Jobs/CronJobs for batch scoring and scheduled retraining; Argo Workflows or
  the orchestrator (see data-engineering.md) for multi-step pipelines.
- Local dev/proof: kind or minikube; a Helm chart that installs on kind is a
  credible portfolio/deployment artifact.

## Helm

One chart per service; values.yaml holds env-specific config (image tag,
replicas, resources, HPA bounds, model URI). Templates stay logic-light.
`helm rollback` is your one-action model rollback if the model URI lives in
values. Lint + template-render in CI. For fleet management, ArgoCD (GitOps):
the cluster state converges to what's in git — deployments become PRs,
audit trail for free.

## Terraform / IaC

Everything that outlives a pod is Terraform: VPCs, clusters, buckets,
registries, DBs, IAM. Remote state with locking (S3+Dynamo / GCS / Terraform
Cloud); one workspace per env; modules for repeated shapes (a "model-serving
stack" module). Plan in CI, apply on merge with approval. Never click-ops
prod — the unrecorded change is the one that breaks reproducibility.

## CI systems

GitHub Actions is the default (see `assets/ci-ml.yml`): lint+typecheck →
tests (incl. data-contract tests) → build+scan image → smoke-run pipeline on
sampled data → push → deploy via Helm/ArgoCD. GitLab CI equivalent where
GitLab is the house; Jenkins only when it's already entrenched. ML-specific
CI additions: eval-set regression job on prompt/model changes; scheduled
retraining workflows are CI too (workflow_dispatch/cron).

## Cloud service mapping (recommend within the user's cloud first)

| Capability | AWS | GCP | Azure |
|---|---|---|---|
| Managed ML platform | SageMaker | Vertex AI | Azure ML |
| Managed k8s | EKS | GKE | AKS |
| Object store | S3 | GCS | Blob |
| Warehouse | Redshift | BigQuery | Synapse/Fabric |
| Orchestration (managed) | MWAA (Airflow) | Cloud Composer | Data Factory |
| Streaming | MSK/Kinesis | Pub/Sub | Event Hubs |
| LLM APIs | Bedrock | Vertex (Gemini) | Azure OpenAI/AI Foundry |
| Secrets | Secrets Manager | Secret Manager | Key Vault |
| Serverless inference | SageMaker serverless/Lambda | Cloud Run | Container Apps |

Managed platform vs DIY-on-k8s trade-off: managed = speed + less ops, cost
premium + lock-in; DIY = portability + cost control at scale + ops burden.
Small team, one cloud → lean managed. Platform team, multi-model fleet → k8s
core with managed edges.

## GPU infrastructure

Right-size: L4/A10-class for most inference; A100/H100-class for training and
large-LLM serving; CPU is fine for small classical models. Levers: spot/
preemptible for interruptible training (checkpoint!), reserved/committed for
steady serving, fractional GPUs (MIG/time-slicing) for small models,
scale-to-zero for spiky internal tools. Measure GPU utilization — idle GPUs
are the most common ML cost leak.

## Cost engineering

Tag everything by model/project; per-model cost dashboards next to quality
dashboards. Biggest wins in order: batch instead of online where tolerable →
right-sized instances → quantization/distillation → caching (feature cache,
prompt cache, response cache) → autoscaling floors/ceilings reviewed →
storage lifecycle rules (old artifacts to cold storage). For LLM APIs: token
budgets per feature, prompt-cache-friendly prompt structure, small-model
routing with escalation.
