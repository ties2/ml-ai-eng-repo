# Production ML Repo Structure

Reference layout — adapt, don't cargo-cult. The invariants: src-layout
package, config out of code, tests exist, pipelines are entrypoints not
notebooks, infra is code, README sells the system.

```
ml-service/
├── README.md               # problem → approach → architecture diagram →
│                           # results table (real numbers) → how to run →
│                           # what you'd improve. Often all anyone reads.
├── pyproject.toml           # single source: deps (pinned), tooling config
├── Makefile                 # make test / train / serve / docker — the API of the repo
├── .github/workflows/ci.yml
├── Dockerfile               # multi-stage (see Dockerfile.ml-serving)
├── configs/
│   ├── default.yaml          # hydra/pydantic-settings; env overrides
│   └── production.yaml
├── src/<package>/
│   ├── config.py             # typed settings, env-driven (twelve-factor)
│   ├── data/                 # loading, validation (contracts), snapshots
│   ├── features/             # transformations — SHARED by train & serve
│   ├── train/                # training entrypoint, HPO, evaluation
│   ├── models/               # model wrappers, registry client
│   ├── serve/                # FastAPI app, schemas, model cache
│   └── monitoring/           # metrics, drift reference + PSI
├── pipelines/                # orchestrator DAGs/flows (thin — call src/)
├── tests/
│   ├── unit/                 # features, transforms, utils
│   ├── contracts/            # data-contract suites
│   └── smoke/                # end-to-end pipeline on sample data
├── notebooks/                # exploration ONLY; promoted code moves to src/
├── infra/                    # terraform modules
└── deploy/helm/<service>/    # chart; values.yaml carries image tag + model URI
```

Rules that keep it production-grade:
- Nothing imports from `notebooks/`. Notebooks import from `src/`.
- `features/` is the only place transformation logic lives — training and
  serving both import it (or it ships inside the model Pipeline). This is
  the structural fix for train/serve skew.
- Every entrypoint is a console script / `python -m`, runnable in the
  container, parameterized by config — no `path/to/my_data.csv` hardcoded.
- Tests + CI even at MVP: a few pytest tests and a green Actions badge is
  the #1 "production engineer" signal reviewers screen for.
