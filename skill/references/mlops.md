# MLOps Reference

Contents: maturity model · pipeline architecture · CI/CD/CT/CM · deployment
patterns · model registry · feature stores · data versioning · drift &
monitoring · automated retraining · incident playbook.

## Maturity model (Google) — locate the user before designing

- **Level 0** — manual, notebook-driven, script handovers. Most teams.
- **Level 1** — automated training pipeline; the *pipeline* is deployed, not
  the model. Continuous Training (CT) on new data/triggers.
- **Level 2** — full CI/CD for pipelines themselves: source-controlled
  components, automated build/test/deploy of pipeline code, staged rollout.

Design one level above where the team is, not three. A 3-person team does not
need Level 2 + Kubeflow; it needs versioning, one orchestrated pipeline, and
a registry.

## The pipeline is the product

Deploy pipelines, not models. Standard stages, each a versioned, testable
component with declared inputs/outputs:

```
ingest → validate data → transform/features → train → evaluate
      → validate model (gate) → register → deploy → monitor ─┐
        ▲                                                     │
        └────────────── retraining trigger ◄──────────────────┘
```

A model version = code version + data version + params + environment. If any
of the four is untracked, reproducibility is broken. Minimum viable tracking:
git SHA, dataset snapshot/hash, params + metrics in MLflow (or W&B), container
digest.

## CI/CD/CT/CM for ML

- **CI**: unit tests for feature code, data-contract tests (schema, ranges,
  null rates — Great Expectations/pandera), pipeline smoke test on a data
  sample, container build. Runs on PR.
- **CD**: promotion is a registry stage transition (Staging → Production)
  executed by automation, never by copying files. Gate on the model
  validation suite (below).
- **CT**: triggers — schedule, drift threshold breached, new labeled data
  volume, upstream schema change. New model auto-promotes **only if** it
  beats production on the frozen test set; otherwise alert a human.
- **CM**: see Drift & monitoring.

Model validation gate (codify all of these; block or require sign-off):
beats naive baseline · beats current production on the same frozen test set ·
per-slice performance (no protected/critical segment below floor) · latency
budget on production-shaped hardware · calibration if scores are consumed as
probabilities · reproducibility (re-train with same seed within tolerance).

## Deployment patterns — choose by blast radius

| Pattern | What | Use when | Cost |
|---|---|---|---|
| Recreate | swap in place | internal, low stakes | downtime risk |
| Blue-green | two full envs, switch LB | need instant rollback | 2× infra briefly |
| Canary | 1–10% traffic to new model, watch metrics, ramp | default for online models | routing logic + metrics per version |
| Shadow | new model gets a copy of traffic, responses discarded, outputs compared | risky changes, new architecture, no user impact tolerated | 2× inference cost |
| A/B | split by user for *business* metric | model metric ≠ business metric | experiment infra + stats discipline |

Rollback must be one action (re-point registry alias / Helm rollback), tested
regularly. Rollback is the last line of defense when every gate has failed.

Batch vs online vs edge: prefer **batch** whenever the consumer can tolerate
staleness (nightly scoring into a table is dramatically cheaper and simpler);
**online** when each request needs a fresh answer (fraud, ranking); **edge**
when bandwidth/privacy/scale favor on-device (export ONNX/TensorRT/GGUF; plan
for version sprawl — embed model version in telemetry).

## Model registry

The registry is the single source of truth for "what is production". Each
version carries lineage (run → data → code → env), stage, and metrics.
MLflow Model Registry is the default self-hosted choice; SageMaker/Vertex
model registries when already on that cloud. Serving loads by alias
(`models:/name@production`), never by file path — that's what makes promotion
and rollback atomic.

## Feature stores

Solve two problems: **train/serve skew** (same transformation code both
places) and **point-in-time correctness** (no future leakage in training
joins). Components: offline store (warehouse/lake — training + batch),
online store (Redis/Valkey/DynamoDB — ms lookups), and a definitions registry.

Adopt when: multiple models share features, online inference needs
precomputed features, or teams re-implement the same features. Skip when: one
model, batch-only — a dbt table + a transformation library shared by training
and serving is enough. Feast is the open-source default; Tecton, Vertex/
SageMaker Feature Store managed. Cheapest skew insurance regardless: bake
preprocessing *into* the exported model pipeline (sklearn Pipeline, or a
shared feature lib imported by both training and serving).

## Data versioning

Options by scale: immutable snapshots + hash in metadata (simplest, fine to
~10s GB) · DVC (git-like pointers to object storage) · lakehouse table
formats with time travel (Delta/Iceberg — best when Spark/warehouse already
in play: version = snapshot ID). Record the version in every training run.

## Drift & monitoring (CM)

Layered monitoring — each layer catches what the previous misses:

1. **Service health** (Prometheus/Grafana, OpenTelemetry traces): RPS,
   latency p50/p95/p99, error rate, saturation. Standard SRE golden signals.
2. **Data quality on inference traffic**: schema violations, null spikes,
   out-of-range values. Catches upstream breakage the same day.
3. **Drift** — input drift per feature: PSI (rule of thumb: <0.1 stable,
   0.1–0.25 watch, >0.25 act) or KS test vs the training reference
   distribution; prediction drift: output distribution shift (works without
   labels — early warning). Evidently (OSS), Arize/WhyLabs (managed).
4. **Model performance**: true metrics once delayed labels arrive; proxy
   metrics meanwhile (CTR, acceptance rate, human-override rate).

Log every online prediction (features in, output, model version, latency) —
it is the audit trail, the drift input, and tomorrow's training data.
Alert on trends with thresholds tied to actions ("PSI>0.25 on top-10 feature
→ trigger retraining pipeline"), not on noise.

## Automated retraining

Trigger (schedule ∨ drift ∨ label volume) → snapshot fresh data → run training
pipeline → validation gate vs production → auto-promote or page a human.
Always keep the human in the loop for gate *warnings*; full auto-promotion
only after the gate has a track record.

## Incident playbook (interviews love this; production requires it)

Symptom → first moves:
- Quality dropped, no deploy happened → check drift dashboards, then upstream
  data changes (schema, encoding, a source went silent), then label shift.
- Latency spike → check saturation/autoscaling, batch-size/queueing at the
  server, a dependency (feature store / vector DB) slowing down.
- Post-deploy regression → rollback first, diagnose second. Compare shadow/
  canary metrics you (should have) captured.
- Cost blowup → per-model cost dashboards; usual suspects: unbounded
  autoscaling, oversized instances, forgotten experiments, LLM token growth.
