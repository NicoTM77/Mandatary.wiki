# The philosophy behind Mandatary

### Help when you need it. Not unrestricted access forever.

Mandatary began with a practical homelab problem: many Docker containers, a Hermes agent that could help manage them, and no desire to give that agent access to everything all of the time.

An agent can be useful during troubleshooting. It can inspect a container, read logs and help work out what went wrong. But the access needed for one debugging session is not necessarily access it should retain tomorrow.

The tempting solution is to grant access now and remove it later. The problem is the *later* part. Once the immediate problem is solved, cleaning up permissions is easy to forget. A temporary need becomes permanent authority—not because someone deliberately chose it, but because nobody went back to undo it.

**Mandatary exists to make a more deliberate approach practical.**

> Useful autonomy should come from well-defined permissions, not from giving an agent the keys to everything and hoping it exercises restraint.

## 1. Delegate a task, not the entire host

Trust is not an all-or-nothing decision.

Wanting an agent to diagnose one service does not imply wanting it to inspect every other container, restart unrelated services or run arbitrary commands. Even within one container, reading logs and changing its state are different kinds of authority.

The design therefore asks specific questions:

- **Who** is making the request?
- **Which container** does it concern?
- **Which operation** is permitted?
- **For how long** should that permission exist?

The goal is useful independence inside an explicit boundary—not a choice between an agent that can do nothing and one that can do everything.

## 2. Asking for access should be a normal workflow

An agent should not need every possible permission in advance just to remain useful.

The planned request-and-approval workflow lets it ask for the container operations it needs. The administrator can deny the request, grant access temporarily, or deliberately make the permission permanent.

For example, a troubleshooting session might look like this:

1. You ask the agent to investigate an unhealthy service.
2. It requests access to that container's status and logs.
3. You approve a temporary grant.
4. The agent investigates within that scope. If it needs restart permission, that is a separate decision—not something implied by permission to read logs.
5. The temporary grant expires without requiring you to remember a cleanup task.

Permanent access still has a place for recurring responsibilities. The important distinction is that **permanent access should be intentional**, not an accidental consequence of yesterday's debugging session.

*Roadmap boundary: access requests, approvals and temporary grants are planned Phase 2 functionality. This example describes the intended workflow, not an available feature today.*

## 3. Account for how people actually work

A permission system that depends on perfect administrative discipline is asking too much.

People are busy. During an outage, solving the immediate problem takes priority. Afterward, attention moves elsewhere. A reminder to revoke access is weaker than a grant with an enforced expiry.

Mandatary's philosophy is not to blame people for taking shortcuts. It is to reduce the need for those shortcuts: make scoped access understandable, make requests easy to handle, and make temporary access end without another chore.

**Security should fit the workflow, rather than depend on everyone remembering an extra step.**

## 4. Enforce the boundary outside the agent

Telling an agent “only touch this container” expresses an intention. It is not the same as preventing operations outside that scope.

Mandatary places enforcement between the caller and Docker. The agent requests an operation; the intermediary checks identity, target and permission before executing it. REST and MCP are different interfaces to the same authorization rules—not alternative ways around them.

This is not a claim that agents are inherently untrustworthy. It is recognition that mistakes happen, instructions can be misunderstood and integrations can be compromised. Limiting available authority limits what those failures can affect.

That boundary only helps if callers cannot bypass it. Giving the same agent direct Docker socket access would undermine the purpose of mediating its requests.

## 5. Permission must remain meaningful after approval

An approval is not the end of the security decision.

Expiry and revocation must actually stop authorizing further work, with defined handling for operations and streams already in progress. Discovering that a container exists must not imply permission to operate it. A recreated container must not silently inherit authority intended for a different identity.

When the system cannot establish a required identity or safety condition, uncertainty must not turn into permission. These are core design obligations, not optional hardening after the convenient parts work.

## 6. Keep the intermediary understandable and maintainable

Mandatary is intended to reduce the risk of delegated Docker access, but it also occupies a privileged position itself. Adding an intermediary does not make that privilege disappear.

That is why the project favors a defined operation catalog over an unrestricted Docker proxy, shared authorization logic over interface-specific exceptions, and a compact deployment over unnecessary infrastructure. Security-sensitive behavior needs tests and review; dependencies and updates need ongoing attention.

Feature breadth is not the only measure of progress. A smaller system with clear, enforced boundaries is more valuable than a larger one whose permissions are difficult to reason about.

---

## The guiding question

**What does this agent need to do, on which container, and for how long?**

Mandatary aims to make answering that question—and enforcing the answer—easy enough to be the normal way of working.

[Back to Home](Home) · [Development roadmap](https://github.com/NicoTM77/Mandatary/blob/main/roadmap.md) · [Security contracts](https://github.com/NicoTM77/Mandatary/blob/main/security-contracts.md)

*This page explains the project's motivation and design principles. It does not replace the versioned architecture and security contracts, establish release readiness, or claim that planned features are implemented.*
