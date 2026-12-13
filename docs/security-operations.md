# Security, privacy and operations

## Security baseline
Align secure development to NIST SSDF. Threat-model public endpoints and sensitive systems. Apply least privilege, separation of duties, short-lived credentials and workload identity. Store secrets in approved secret managers; encrypt data in transit/at rest; define key rotation/revocation. Validate untrusted input, parameterize database access, protect against injection/SSRF/request forgery. Enforce tenant isolation at API, service, storage and administration layers. Maintain SBOM, dependency/licence scans, SAST, secret scans, patch SLAs and security-event logs. Never log secrets or unnecessary personal data.

## Network security controls
Apply DDoS protections, rate limits, abuse detection, origin shielding, secure TLS defaults, certificate expiry monitoring, DNS change audit, registrar account MFA and transfer locks where supported, privileged access reviews, secure tunnel key rotation, segmentation and egress controls. Define emergency domain/DNS change authorization and recovery. Validate third-party provider controls and exit options.

## Privacy
Classify data Public/Internal/Confidential/Restricted. Record purpose, lawful basis where applicable, fields, sources, recipients, locations, retention, deletion, processors and cross-border transfers. Minimize data; conduct privacy impact assessments when risk warrants.

## Production readiness
Named service/on-call owners; approved architecture and threat model; tested deploy/rollback; dashboards and actionable alerts; runbooks; SLO/support hours; capacity and cost limits; access/secrets review; tested backups/restores; documented RTO/RPO; incident escalation and customer communication. A capability is not operational until these controls are evidenced.

## Reliability and incident response
Define availability, latency, DNS resolution, edge response, cache/origin, routing and connectivity indicators as appropriate. Monitor regional health, provider dependencies, saturation and certificate/domain expiry. On incident: declare severity, assign incident commander, stabilize/contain, communicate through approved channels, recover and validate, preserve evidence, conduct blameless review and track actions.

## Continuity and cost
Record RTO/RPO, backup/restore, provider outage, credential compromise, regional failure and accidental deletion procedures. Test restores. Assign cost owner, quotas, budgets and scaling limits. No paid resources without approved budget/change authority.
