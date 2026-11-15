# Implementation status

> **In active development — the roadmap is not complete.** There is no release, no published image and no support or
> compatibility promise. A component that passed its tests is not a finished product. Nothing on this page claims NIST,
> FIPS, WCAG or product-qualification conformance. The repository and its reviewed pull requests are authoritative;
> this page is a navigation aid and can lag behind them.

## Implemented in the repository (merged to `main` before P1.19, tested)

| Area | Where to read more |
|---|---|
| Static Go binary with the embedded admin web app; SQLite store with authenticated encryption and a required master key | [Storage](https://github.com/NicoTM77/Mandatary/blob/main/docs/storage-repository.md) |
| First-administrator setup (host-local token, verified mail address, TOTP), password and TOTP/WebAuthn sign-in, account security, local recovery | [Setup and recovery](https://github.com/NicoTM77/Mandatary/blob/main/docs/setup-recovery.md) |
| Policy administration: users, groups, agents, per-container allow and deny rules, agent credentials | [Policy administration](https://github.com/NicoTM77/Mandatary/blob/main/docs/policy-administration.md) |
| REST and MCP for the six container operations (logs, status, configuration, start, stop, restart) behind one shared authorizer | [API and MCP](https://github.com/NicoTM77/Mandatary/blob/main/docs/api-mcp.md) |
| Docker backend with self-protection: Mandatary and its labelled peers are never visible or operable; uncertain identity keeps Docker access closed | [Docker backend](https://github.com/NicoTM77/Mandatary/blob/main/docs/docker-backend.md) |
| Usage counters, logical backup and quarantine-first restore | [Usage](https://github.com/NicoTM77/Mandatary/blob/main/docs/usage-accounting.md), [backup and restore](https://github.com/NicoTM77/Mandatary/blob/main/docs/backup-restore.md) |

## Production image and deployment files (P1.19, [pull request #24](https://github.com/NicoTM77/Mandatary/pull/24))

The production image (distroless, non-root, read-only root), the Compose and reverse-proxy examples, the readiness probe and
the deployment guide (`docs/deployment.md`). Only the repository owner merges, so these files are on the pull request's branch until
that merge and on `main` afterwards; check the pull request for its current state. Exercised on `linux/amd64` in an isolated test
environment; `linux/arm64` is covered by CI only. See [Running Mandatary](Running-Mandatary).

## Planned — not yet implemented

* Phase 1 release evidence (P1.20) and the final release gate.
* **Phase 2:** permission-scoped discovery, access requests and approvals, temporary grants, usage reporting, controlled `exec`.
* **Phase 3:** multiple administrators, Authentik sign-in, personal session controls, policy-change auditing.
* **Phase 4:** the separate permission-bound container-operations web interface and its listener.
* Remote Docker endpoints, webhooks, an MCP stdio bridge, a published image.

## Known limitations

The [findings ledger](https://github.com/NicoTM77/Mandatary/blob/main/docs/findings-ledger.md) lists every recorded limitation and open
verification item with an owner. The most relevant today: Docker-backed behaviour has been exercised against a real daemon on one OS and
one CPU in an isolated environment, not on every supported target; per-IP throttling behind a proxy sees the proxy address; and the
[Security model](Security-model-and-limitations) page describes what Mandatary does not protect against.

[Home](Home) · [Developer guide](Developer-guide) · [Running Mandatary](Running-Mandatary)
