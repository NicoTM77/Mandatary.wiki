# The philosophy behind Mandatary

### Help when you need it. Not unrestricted access forever.

Mandatary began with a practical homelab problem: many Docker containers, a Hermes agent that could help manage them, and no desire to give that agent access to everything all of the time.

An agent can be useful during troubleshooting. It can inspect a container, read logs and help work out what went wrong. But the access needed for one debugging session is not necessarily access it should retain tomorrow.

The tempting solution is to grant access now and remove it later. The problem is the *later* part. Once the immediate problem is solved, cleaning up permissions is easy to forget. A temporary need becomes permanent authority—not because someone deliberately chose it, but because nobody went back to undo it.

**Mandatary exists to make a more deliberate approach practical—and to reduce what sensitive information reaches the agent in the first place.** Container inspection should help explain a service without unnecessarily exposing its credentials, especially when the agent uses a cloud-hosted model.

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

## 5. Permission to inspect is not permission to disclose secrets

Limiting what an agent can do is only half the problem. What it receives matters too.

Container configuration can contain API keys, passwords, tokens and other credentials in environment variables. An agent investigating an ordinary configuration problem could encounter those values without needing or intending to use them. If its tool results are sent to a cloud-hosted model, those secrets can leave the homelab and enter the model provider's processing context. No malicious action is necessary: simply returning the raw configuration can create the exposure.

Mandatary therefore treats **secret redaction as part of the access boundary**, not as a presentation preference. The approved configuration-inspection design returns a sanitized view, redacting environment values identified by secret-name patterns or high-entropy detection before they reach the caller. Permission to inspect configuration is not an exception that permits retrieving those values unredacted.

The point is to let an agent understand how a service is configured without unnecessarily handing it the credentials that service uses. Asking the agent not to repeat a secret is too late if the secret has already been sent to the model.

This matters especially with cloud-backed agents, but it is useful with local models too: avoiding unnecessary disclosure reduces what can spread into conversation histories, diagnostics and downstream integrations. Mandatary's own logging must also avoid becoming another route for secret exposure.

**Redaction reduces risk; it is not a guarantee that every possible secret will be recognized.** Names and value heuristics cannot reliably identify all sensitive information, and sanitizing configuration does not make arbitrary application logs or other output secret-free. Scope permissions narrowly, avoid putting credentials into diagnostic output, and treat the remaining disclosure risk explicitly.

## 6. Permission must remain meaningful after approval

An approval is not the end of the security decision.

Expiry and revocation must actually stop authorizing further work, with defined handling for operations and streams already in progress. Discovering that a container exists must not imply permission to operate it. A recreated container must not silently inherit authority intended for a different identity.

When the system cannot establish a required identity or safety condition, uncertainty must not turn into permission. These are core design obligations, not optional hardening after the convenient parts work.

## 7. Keep the intermediary understandable and maintainable

Mandatary is intended to reduce the risk of delegated Docker access, but it also occupies a privileged position itself. Adding an intermediary does not make that privilege disappear.

That is why the project favors a defined operation catalog over an unrestricted Docker proxy, shared authorization logic over interface-specific exceptions, and a compact deployment over unnecessary infrastructure. Security-sensitive behavior needs tests and review; dependencies and updates need ongoing attention.

Feature breadth is not the only measure of progress. A smaller system with clear, enforced boundaries is more valuable than a larger one whose permissions are difficult to reason about.

---

## How Mandatary is developed

Mandatary is primarily developed and maintained by AI agents, orchestrated through **Hermes Agent**, using models from **OpenAI and Anthropic**. Their work includes implementation, testing, documentation and automated code review.

**Final review and project decisions remain human responsibilities.** **NicoTM77** reviews pushed code and makes the final decisions on architecture, security constraints, scope and acceptance. Agent-generated reviews support that process; they do not replace his judgment or approval.

This is an intentional part of the project: using agents to do useful technical work while keeping their authority bounded and human accountability explicit. AI involvement is not a guarantee of correctness or security; changes still need evidence, tests and review. Human oversight is not a claim of an independent security audit or certification.

## The guiding question

**What does this agent need to do, on which container, and for how long?**

Mandatary aims to make answering that question—and enforcing the answer—easy enough to be the normal way of working.

[Back to Home](Home) · [Development roadmap](https://github.com/NicoTM77/Mandatary/blob/main/roadmap.md) · [Security contracts](https://github.com/NicoTM77/Mandatary/blob/main/security-contracts.md)

*This page explains the project's motivation and design principles. It does not replace the versioned architecture and security contracts, establish release readiness, or claim that planned features are implemented.*
