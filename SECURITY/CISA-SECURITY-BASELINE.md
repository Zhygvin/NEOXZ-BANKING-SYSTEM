# CISA-Aligned Security Baseline for NEOXZ Applications

This baseline defines engineering requirements; it does not certify the repository or assert that runtime controls are active.

1. **Secrets:** Never place provider API keys, private keys, service credentials, or privileged tokens in browser bundles, source code, committed configuration, or logs. Use server-side secret management; rotate credentials that may have been exposed; scan every change.
2. **Identity:** Enforce least privilege, strong authentication and MFA for privileged access, secure session handling and recovery, and auditable administration.
3. **API security:** Authenticate and authorize sensitive operations server-side. Apply rate limits, input validation, request-size limits, output minimization, and abuse monitoring.
4. **Data protection:** Classify personal and financial data; encrypt in transit and at rest; define access, retention, deletion, and incident-handling controls.
5. **Supply chain:** Pin dependencies, review provenance, monitor advisories, scan dependencies and source, and produce a software bill of materials for releases.
6. **Vulnerability management:** Prioritize by exposure and impact, including CISA Known Exploited Vulnerabilities where relevant; assign owners and remediation deadlines.
7. **Audit integrity:** Do not treat browser storage or client-generated hashes as authoritative financial records. Use server-side append-only audit events and independently verifiable provenance.
8. **AI safety:** Treat prompts, retrieved content, model outputs, and generated artifacts as untrusted. AI triage is not deterministic security validation.
9. **Resilience:** Maintain tested backups, recovery objectives, restoration exercises, incident playbooks, and evidence preservation.
10. **Disclosure:** Maintain a coordinated vulnerability disclosure channel and documented intake, triage, remediation, and researcher communication.

## Release gate
Do not release with known exposed credentials, critical exploitable vulnerabilities, missing authorization on sensitive APIs, or unverified financial/audit integrity. Require code review, automated tests, secret and dependency scanning, deployment approval, and rollback readiness.

## Verification
These are requirements, not claims of implementation. Independently verify hosting, identity, secrets, database policies, monitoring, and backups. CISA is a U.S. technical reference; assess Philippine legal obligations separately.
