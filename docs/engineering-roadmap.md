# Engineering standards and roadmap

## Engineering standards
Use supported runtimes, reproducible locks, strict typing where available, runtime validation at trust boundaries, cohesive modules, documented interfaces, formatting/lint/static analysis and no secrets/customer data in Git. Tests should include unit, integration, API contract, migration/configuration, end-to-end, security, performance, failover and recovery cases. Use synthetic or approved masked data.

Public contracts define authentication, authorization, pagination, rate limits, idempotency, errors and deprecation. Prefer backward-compatible schema evolution. Use short-lived branches, descriptive commits and PRs stating purpose, risk, test evidence, rollout and rollback. CI runs lint, type checks, tests, SAST, secret/dependency/licence/SBOM scans and infrastructure validation as applicable. Promote immutable artefacts with release provenance and approvals.

## Roadmap gates (no dates implied)
1. Foundation: assign owners, reconcile catalogue with Metadusk Inc, protect branches, establish CI, ADR and threat-model processes.
2. Design: prioritize DNS/domain, CDN, edge, routing and connectivity capabilities by user need, risk, reach, cost and operational readiness; document topology, contracts and threats.
3. Build/validate: implement bounded capabilities, test failover, abuse controls, isolation, telemetry, recovery and regional behaviour.
4. Operate/scale: SLOs, on-call, support, incident reviews, cost governance and periodic access reviews.
5. Lifecycle: dependency reviews, customer migration, domain transfer/renewal, deprecation and data disposition.

Every item records owner, status, outcome, dependencies, risks, evidence, next decision and last-updated date. Do not invent dates or mark complete without evidence.
