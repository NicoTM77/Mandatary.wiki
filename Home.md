# Mandatary

### Give agents the access they need—not the Docker socket.

Mandatary is a **security-first Docker access intermediary** for tools, automation and AI agents. Its goal is straightforward: let an administrator decide **who may perform which operation on which container**, and enforce those decisions consistently through a REST API and an MCP server.

Instead of giving every integration direct access to Docker, Mandatary places an explicit authorization boundary between callers and the host.

> **Development status:** Mandatary is under active development toward its first release. This page introduces the approved design and roadmap; it is not a claim that every capability below is implemented, released or ready for production. Consult the repository and reviewed implementation evidence for current availability.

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

These are release goals, not a list of currently available features. Authentication design targets and standards mappings do **not** establish NIST or FIPS conformance.

### Beyond the first release

| Phase | Planned focus |
|---|---|
| **2** | Permission-scoped discovery, access requests and approvals, temporary grants, usage reporting and controlled exec. |
| **3** | Multiple administrators, Authentik sign-in, personal session controls and policy-change auditing. |
| **4** | A separate, permission-bound container-operations web interface. |

The [roadmap](https://github.com/NicoTM77/Mandatary/blob/main/roadmap.md) defines the full phase boundaries and acceptance criteria.

## Explore the project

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

---

**Documentation boundary:** this wiki is an introduction and navigation layer. Versioned architecture, security contracts and implementation documentation live in the main repository. Planning documents may retain historical status snapshots; planned behavior is not proof of shipped functionality.
