# Mandatary

### Give agents the access they need—not the Docker socket.

Mandatary is a **security-first Docker access intermediary** for tools, automation and AI agents. Its goal is straightforward: let an administrator decide **who may perform which operation on which container**, and enforce those decisions consistently through a REST API and an MCP server.

Instead of giving every integration direct access to Docker, Mandatary places an explicit authorization boundary between callers and the host.

> **Under development toward the first release.** This wiki describes the design and roadmap, not a production-ready feature set. Consult the repository and reviewed implementation evidence for current availability.

---

## The idea

```text
Tools · Automation · AI agents
              │
         REST API / MCP
              │
          Mandatary
   Identity → Policy → Operation
              │
         Docker Engine
```

An agent might be allowed to read one container's logs and restart another, while being denied every other operation. Visibility is not permission, and administrative access to policy management does not automatically grant permission to operate containers.

**Mandatary is not an unrestricted Docker API proxy.** The approved design exposes a defined operation catalog, validates requests and applies authorization before invoking Docker.

## Design principles

| Principle | What it means |
|---|---|
| **Explicit, scoped access** | Permissions bind identities to specific container operations; access is denied by default. |
| **Limit sensitive output** | Sanitize configuration before it reaches the caller, reducing accidental credential exposure to agents and cloud models. |
| **One authorization model** | REST and MCP must enforce the same rules, including revocation and expiry. |
| **Security before convenience** | Uncertain identity or safety state must not silently become permission. Direct Docker socket access remains highly privileged. |
| **Small deployment footprint** | A Go backend, embedded web assets and SQLite storage, without a separate database service. |
| **Maintainable by design** | Reviewed dependencies, automated tests, reproducible developer commands and documented support boundaries. |

## What is planned

### First release: secure single-host access

The Phase 1 target combines:

- **Per-container permissions** for users, groups and agent identities.
- **REST and MCP interfaces** for logs, status/configuration inspection, start, stop and restart.
- **An administration UI** with dark and light themes.
- **Local account security**, including TOTP and FIDO2/WebAuthn, with assurance-sensitive authorization.
- **Persistent policy storage**, usage accounting and logical backup/restore.
- **A hardened Docker image and Compose examples**, backed by isolated integration and release testing.

For the boundaries behind these goals, including redaction limits and authentication-assurance claims, see [Security model and limitations](Security-model-and-limitations).

### Beyond the first release

| Phase | Planned focus |
|---|---|
| **2** | Permission-scoped discovery, access requests and approvals, temporary grants, usage reporting and controlled exec. |
| **3** | Multiple administrators, Authentik sign-in, personal session controls and policy-change auditing. |
| **4** | A separate, permission-bound container-operations web interface. |

The [roadmap](https://github.com/NicoTM77/Mandatary/blob/main/roadmap.md) defines the full phase boundaries and acceptance criteria.

## Explore the project

**Using or developing it today:** the roadmap is not yet complete and there is no release. [Implementation status](Implementation-status) separates what exists from what is planned, the [Developer guide](Developer-guide) covers building and testing, and [Running Mandatary](Running-Mandatary) summarizes the image and Compose deployment (isolated test environments only).

**Development model:** primarily AI-developed and maintained through Hermes Agent, using OpenAI and Anthropic models, with final human review and project direction by **NicoTM77**. See [How Mandatary is developed](Philosophy#how-mandatary-is-developed).

Read [The philosophy behind Mandatary](Philosophy) for the homelab problem that started the project, why temporary access matters, and the principles behind its design.

Read [Security model and limitations](Security-model-and-limitations) for the intended enforcement boundary, secret-redaction scope, cloud-model disclosure risk and what Mandatary does not protect against.

| Start here | What you will find |
|---|---|
| [Repository](https://github.com/NicoTM77/Mandatary) | Source code, implementation documentation and development activity. |
| [Project notes](https://github.com/NicoTM77/Mandatary/blob/main/project-notes.md) | Product intent, agreed requirements and scope distinctions. |
| [Roadmap](https://github.com/NicoTM77/Mandatary/blob/main/roadmap.md) | Planned releases and measurable acceptance criteria. |
| [Technical decisions](https://github.com/NicoTM77/Mandatary/blob/main/technical-decisions.md) | Architecture, identity model, permissions and technology choices. |
| [Development guide](https://github.com/NicoTM77/Mandatary/blob/main/development.md) | Local setup and container-build-free development workflows. |
| [Security contracts](https://github.com/NicoTM77/Mandatary/blob/main/security-contracts.md) | Threat boundaries, fail-closed behavior and security acceptance obligations. |
| [Support and deployment matrix](https://github.com/NicoTM77/Mandatary/blob/main/support-and-deployment-matrix.md) | Toolchain policy, target environments and deployment requirements. |

## Reporting a vulnerability

Use **Report a vulnerability** on the repository's [Security Advisories page](https://github.com/NicoTM77/Mandatary/security/advisories) to report suspected security issues privately. Do not disclose sensitive findings in public issues or pull requests. See [reporting guidance](Security-model-and-limitations#reporting-a-vulnerability) for what to include.

---

Versioned architecture, security contracts and implementation documentation live in the repository; this wiki provides an introduction and navigation.
