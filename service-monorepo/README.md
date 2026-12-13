# Metadusk Network Services — Service Monorepo

For deployable network services, APIs, workers, adapters and service infrastructure listed in [the catalogue](../docs/catalogue.md).

Suggested roots: services/<service-id>/; libs/<library-id>/; contracts/<domain>/; infra/<platform-or-environment>/; ops/runbooks/; tests/contract/; tests/integration/; docs/adr/. Add no placeholder deployables. Each service needs owner, purpose, interfaces, dependencies, data classification, deployment/support plan, health checks, SLOs and runbook. Independently deployable means independent release, configuration, health, rollback and operational ownership.
