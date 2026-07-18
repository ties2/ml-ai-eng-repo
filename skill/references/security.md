# Security Reference (ML/AI systems)

Contents: secrets · identity & access · zero trust · supply chain · model
security · prompt injection · data privacy · compliance · security review
checklist.

## Secrets

Secrets live in a manager (AWS Secrets Manager / GCP Secret Manager / Azure
Key Vault / Vault), injected at runtime — never in git, images, notebooks, or
`.env` files that get committed. Rotate; scope per service; scan repos and
images for leaked keys in CI (gitleaks/trufflehog). API keys for LLM
providers are production secrets: server-side only, never shipped to a
browser or mobile client.

## Identity & access (RBAC / IAM)

Least privilege per workload identity (IRSA on EKS / Workload Identity on
GKE / managed identities on Azure) — pods get roles, not long-lived keys.
Separate roles for: training (read data, write artifacts), serving (read one
model, write logs), pipeline orchestration. Humans: role-based groups, no
shared accounts, MFA, short-lived credentials via SSO. Data access is tiered:
raw PII ≠ features ≠ aggregates; most ML work needs only the latter two.

## Zero trust posture

No implicit trust from network location: mTLS between services (service
mesh or platform-provided), authn+authz on every internal API (including
model endpoints — an open internal predict endpoint is a data-exfiltration
and cost hole), audit logs on data and model access.

## Supply chain

Pin dependencies (lockfiles) and base images (digests); scan images (Trivy/
Grype) and dependencies in CI; generate SBOMs for regulated environments.
**Model weights are supply chain too**: prefer safetensors (pickle-based
checkpoints can execute code on load — treat untrusted .pt/.pkl as untrusted
code); verify checksums/signatures of downloaded models; restrict which hubs/
registries prod can pull from.

## Model security

- **Endpoint abuse**: authenticate + rate-limit prediction APIs; monitor for
  extraction patterns (systematic probing) and unusual query distributions.
- **Training-data leakage**: models can memorize; don't train on raw secrets/
  PII you wouldn't return in an output. For high-sensitivity data consider
  DP-SGD / aggregation, and test with membership-inference probes if the
  threat model warrants.
- **Poisoning**: control write access to training data and label pipelines;
  data-quality gates catch crude poisoning; provenance tracking catches more.
- Log model + data version for every prediction — incident forensics depends
  on it.

## Prompt injection (OWASP LLM Top 10 #1)

Assume any untrusted content entering the context (web pages, user docs,
emails, tool outputs) may contain instructions. Defenses are layered, none
sufficient alone:

1. **Privilege separation** — the model only wields least-privilege tools;
   consequential actions (send, write, pay, delete) require human approval
   or strong allow-lists. This is the defense that actually holds.
2. Segregate untrusted content structurally (delimiters/tags + system-prompt
   instruction that content inside is data, not instructions).
3. Input/output filtering: injection-pattern heuristics in, PII/secret scan
   and action-intent checks out. Known-weak but cheap.
4. Never put secrets in prompts that untrusted content shares a context with;
   assume anything in context can be exfiltrated by a successful injection.
5. Log full traces; red-team with known injection corpora before launch.

## Data privacy

Data minimization first (don't collect/keep what the model doesn't need).
PII handling: classify columns; pseudonymize/tokenize before the feature
layer where possible; PII redaction on text/logs (Presidio-class tools);
retention policies with automated deletion; regional residency respected in
storage AND processing AND LLM-API choice. Deletion requests (GDPR Art. 17)
must reach: raw data, features, training snapshots — document the model-
retraining stance for erased users.

## Compliance quick map

- **GDPR** (EU data): lawful basis, minimization, deletion, DPIA for
  high-risk processing, automated-decision rights (Art. 22 — human review
  path for consequential fully-automated decisions).
- **HIPAA** (US health): PHI encryption in transit/at rest, access controls
  + audit logs, BAAs with every processor (including cloud + LLM API vendors).
- **EU AI Act**: risk-classify the use case; high-risk systems need risk
  management, data governance, logging, human oversight, documentation.
- **NIST AI RMF** — use as the risk-management skeleton (govern/map/measure/
  manage) even when no regulation forces it.
When compliance is in scope, name it in the design doc's Security section and
tie specific controls to specific requirements — vague "we are GDPR
compliant" claims are a smell.

## Security review checklist (run before any launch)

secrets in manager, none in code/images · least-privilege IAM per workload ·
model/predict endpoints authenticated + rate-limited · dependencies + images
pinned and scanned · untrusted model files treated as code · PII classified,
minimized, redacted in logs · prompt-injection defenses if LLM touches
untrusted content · audit logging on data, model, and prediction access ·
rollback and incident runbook exist.
