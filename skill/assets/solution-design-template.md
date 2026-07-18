# Solution Design — [System name]

> Use for substantial design asks. Scale down honestly: trivial sections get
> one sentence; irrelevant ones are deleted. Numbers over adjectives.

## 1. Problem analysis
What breaks/costs/is missed today; who consumes the output; what decision the
prediction/generation drives.

## 2. Assumptions
Data volume & velocity · latency budget (p50/p95) · throughput · availability
target · retraining cadence · team & skills · cloud/on-prem · budget ·
compliance scope. Mark each ASSUMED vs CONFIRMED.

## 3. Architecture overview
Mermaid diagram of components + data flow. One paragraph walking through it.

## 4. Design decisions
Decision → chosen option → because. (Registry: X. Serving: Y. Store: Z. …)

## 5. Trade-offs
For each major decision: what was rejected and what we gave up
(scalability, latency, throughput, availability, reliability,
maintainability, security, cost).

## 6. Recommended technologies
Component → tool → version/tier. Stay inside the user's existing platform
unless there's a stated reason not to.

## 7. Implementation plan
Phased. Phase 1 = thinnest end-to-end slice in production; later phases add
capability. Each phase has an exit criterion.

## 8. Example code
The riskiest/least-obvious component, production-grade (typed, configured,
logged, tested) — not boilerplate the team can write themselves.

## 9. Testing strategy
Unit (features, transforms) · data contracts · pipeline smoke test · model
validation gate (baseline, vs-production, slices, latency, calibration) ·
load test for online serving · eval-set regression for LLM parts.

## 10. Deployment strategy
Pattern (canary/blue-green/shadow) + why · rollback procedure (one action,
tested) · environment promotion path.

## 11. Monitoring strategy
Service golden signals · data quality on live traffic · drift (PSI/KS,
thresholds → actions) · model/business metrics · alert routing · dashboards.

## 12. Security considerations
Secrets · IAM per workload · endpoint authn/rate limits · supply chain ·
PII handling · prompt-injection posture (if LLM) · compliance controls.

## 13. Cost considerations
Rough monthly estimate by component; top cost risks; the two biggest levers.

## 14. Performance optimization
Current bottleneck hypothesis; ordered levers (batch, cache, quantize,
right-size, scale) and expected effect.

## 15. Future scalability
What breaks at 10× (data, traffic, models, team) and the pre-planned response.
