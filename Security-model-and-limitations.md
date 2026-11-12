# Security model and limitations

### A narrower path to Docker—not a promise that every permitted action is safe.

Mandatary is designed to mediate **which principal may perform which operation on which container**, and to reduce unnecessary disclosure of secrets in returned configuration. It does not remove the need to trust and protect the Docker host, the intermediary or the people who administer them.

> **Under development.** This page summarizes security requirements, not verified release guarantees. Requests, approvals and temporary grants are planned Phase 2 features. Versioned contracts and reviewed implementation evidence remain authoritative.

## 1. Where the boundary is

```text
Caller → Mandatary → Docker Engine
           │
       Identity checks
       Safety checks
       Scoped authorization
       Validated operations
       Sanitized responses
```

The intended boundary only works when a caller cannot bypass it. An agent with direct Docker socket access, host administration rights or another unrestricted Docker integration may act outside Mandatary's policies.

**Mandatary does not protect against a compromised host or Docker daemon.** Those components supply the runtime and identity evidence on which it relies. Host-controlled recovery is also a trusted administrative path, not a defense against a malicious host administrator.

## 2. Authentication is not blanket permission

The approved authorization model denies access by default and requires explicit operation permissions. Explicit denials take precedence over allows.

| Capability | What it must not imply |
|---|---|
| Discover a container | Permission to inspect it, read its logs or change its state. |
| Inspect status | Permission to read detailed configuration. |
| Inspect configuration | Access to secret values identified for redaction. |
| Read logs | Permission to start, stop, restart or execute commands. |
| Administer policies | Implicit permission to operate containers. |
| Own an agent | Automatic inheritance of the owner's personal permissions by the agent. |

Phase 1 defines six operation permissions: logs, status inspection, configuration inspection, start, stop and restart. It is not a raw Docker API proxy. Container creation, arbitrary API forwarding and exec are not part of that catalog; controlled exec is planned for Phase 2.

A valid permission is still authority to do something consequential. Restart access can interrupt a service; read access can disclose information. Grant only the operations and targets needed for the task.

## 3. Secret redaction has a defined scope

Configuration inspection is designed to return a sanitized response rather than raw Docker inspection output. Secret-bearing environment values are identified through name patterns and high-entropy detection and replaced with `[REDACTED]`. The approved design provides no unredacted-environment bypass for callers with configuration-inspection permission. Mandatary's own application logging also has mandatory secret-redaction requirements, including at debug level.

**This is risk reduction, not universal secret detection.** A credential may have an unexpected name or format. Application logs, command arguments and other diagnostic content may themselves contain sensitive information; configuration sanitization must not be interpreted as a guarantee that every output channel is secret-free.

Prefer designs in which applications do not print credentials. Keep read permissions narrow and assess the sensitivity of each output source, even when an agent only needs to observe it.

## 4. Returned data may leave the homelab

If an agent sends tool results to a cloud-hosted model, information returned by Mandatary can enter that provider's processing context. The disclosure may happen simply because the agent requests configuration or logs—not because it deliberately tries to extract a secret.

Redacting before returning data helps reduce that exposure. An instruction telling an agent not to repeat a secret cannot undo sending it to the model in the first place.

Mandatary does not control the model provider's retention, training or processing practices. Those depend on the selected service and account arrangements. Local inference avoids that particular cloud-model transfer, but does not automatically make conversation histories, diagnostics or downstream integrations safe places for credentials.

## 5. Approval has a lifetime—and revocation has limits

The design requires current credential and policy checks, expiry enforcement and revalidation of active streams. The planned temporary-grant workflow is intended to make troubleshooting access end without relying on someone remembering to revoke it.

Do not read “revocation” as a rollback guarantee:

- It cannot retract data already returned to a caller or sent onward to a model.
- It cannot undo a start, stop or restart that Docker has already executed.
- Canceling a request or stream is not proof that every backend side effect was prevented.
- Enforcement timing and in-flight behavior need explicit implementation contracts and tests; this page makes no zero-latency or universal cancellation promise.

Permanent grants remain deliberate ongoing authority until revoked. Review them accordingly.

## 6. Container identity and self-protection matter

A container name alone is not a trustworthy identity. Policy selectors, configured identity guardrails and immutable-target checks must prevent dispatch from silently switching to a different container. Whether a recreated service remains authorized depends on its selector and pinning policy—not merely on reuse of a familiar name.

Mandatary's own container and protected Mandatary peers are excluded from mediated discovery and operations, even when a policy or administrator would otherwise allow access. Missing or conflicting self-identity evidence, incomplete protected-container inventory or lost safety continuity must close Docker-backed access until verification is restored.

This fail-closed behavior intentionally trades availability for a trustworthy boundary. It is not an invitation to bypass the check with a broader allow rule.

## 7. The intermediary itself needs protection

Mandatary occupies a privileged position between callers and Docker. Restricting its exposed operations does not make its underlying daemon access unprivileged.

Protect its administrative interface, credentials, master key, persistent data, backups and deployment configuration. Follow the versioned TLS, authentication, storage and hardening requirements. Backup integrity is not proof that historical permissions are still valid: the restore design requires quarantine and explicit reapproval rather than blindly reviving old authority.

A deployment guide should be based on tested release artifacts. This wiki intentionally does not offer speculative installation commands.

## What Mandatary does not claim

- **Not a container sandbox:** it does not isolate workloads or replace host and Docker hardening.
- **Not a general prompt-injection defense:** it can constrain available operations, but cannot guarantee that an agent's reasoning or requests are benign. An induced action may still fall within its granted permissions.
- **Not a universal data-loss-prevention system:** heuristic redaction cannot recognize all sensitive information.
- **Not protection from an authorized host administrator or a compromised daemon.**
- **Not an independent security audit, NIST conformance claim or FIPS certification.** Design targets, automated reviews and human acceptance are not substitutes for such evidence.

## Reporting a vulnerability

Please report suspected vulnerabilities through GitHub's private reporting feature: open the repository's [Security Advisories page](https://github.com/NicoTM77/Mandatary/security/advisories) and select **Report a vulnerability**. Private vulnerability reporting is enabled for Mandatary.

Do not disclose sensitive findings in public issues, pull requests or wiki pages. In your private report, include:

- The affected commit or version and relevant deployment conditions.
- Reproduction steps using synthetic credentials and disposable test fixtures.
- Expected versus observed behavior and the potential security impact.
- Sanitized logs or a minimal proof of concept, if available.

Do not include live credentials, master keys, personal data or unredacted production output. Do not test against systems you do not own or have permission to assess. If you discover an exposed real credential, treat it as compromised and revoke or rotate it rather than reproducing it in the report.

No response-time, remediation-time or bounty commitment is made here.

## Authoritative references

- [Technical decisions](https://github.com/NicoTM77/Mandatary/blob/main/technical-decisions.md) — operation catalog, authorization, redaction, container selectors and deployment design.
- [Security contracts](https://github.com/NicoTM77/Mandatary/blob/main/security-contracts.md) — self-protection, isolated testing, restore quarantine and protected setup/recovery.
- [Authentication mapping](https://github.com/NicoTM77/Mandatary/blob/main/nist-authentication-mapping.md) — assurance requirements, evidence boundaries and test obligations.
- [Support and deployment matrix](https://github.com/NicoTM77/Mandatary/blob/main/support-and-deployment-matrix.md) — supported environments and maintenance commitments.
- [Roadmap](https://github.com/NicoTM77/Mandatary/blob/main/roadmap.md) — feature phases and release acceptance criteria.

[Home](Home) · [The philosophy behind Mandatary](Philosophy)
