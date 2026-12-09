# ADR 0002: Build a thin code-first orchestration layer instead of adopting a low-code platform or a heavy framework

- **Status**: Accepted
- **Date**: 2026-12-09
- **Deciders**: platform architect, security lead, tech lead of the assistant team
- **Related**: [ADR 0001](0001-llm-provider-strategy.md), [container diagram](../docs/diagrams/c4-container.md), repository `mcp-agent-toolkit`

## Context

Each turn of the Support Assistant follows a flow: resolve the tenant, retrieve knowledge, decide whether to answer, call a tool or hand off, call the model, validate the output, and record everything. This orchestration logic is where most security rules live: which tools a user may trigger, when a human must confirm, how untrusted content is separated from instructions.

There are several ways to build it, from visual low-code workflow tools to full agent frameworks to plain code on top of provider SDKs. We must choose before the first tenant pilot, because the choice shapes testing, deployment and who can change the flow.

## Decision drivers

- **Security enforceability**: permission checks and guardrails must be impossible to bypass by editing a flow in a UI, and must be reviewable in pull requests.
- **Testability**: flows must run deterministically in CI with fake models, as part of the normal test suite.
- **Multi-tenancy**: per-tenant configuration without duplicating flows per tenant.
- **Change speed**: a new tool or rule should ship in days, with review.
- **Dependency risk**: fast-moving libraries with frequent breaking changes increase maintenance cost and supply-chain exposure.

## Considered options

1. A low-code workflow automation platform, hosted or self-hosted.
2. A full agent framework (for example LangChain or LangGraph) as the backbone of the assistant.
3. A thin code-first orchestration layer built on the provider-neutral gateway API and the Model Context Protocol (MCP) for tools, using libraries only for isolated concerns.
4. A managed agent platform from a model or cloud provider.

## Decision

Chosen option: **3, a thin code-first orchestration layer**. The turn flow is ordinary application code with explicit steps, typed inputs and outputs, and unit tests with a fake LLM. Tools are exposed through MCP servers so that tool definitions, permissions and transport are standard. Libraries are allowed for well-bounded concerns (text splitting, schema validation, retries) behind our own interfaces, so they can be replaced.

Low-code platforms remain acceptable for **non-critical back-office automations** that do not handle end-user conversations or tenant data, for example internal reporting notifications.

## Pros and cons of the options

### Option 1: low-code workflow platform

- Good, because non-developers can see and adjust flows, and prototypes are very fast.
- Good, because it ships many ready-made connectors.
- Bad, because security logic lives in a UI, where changes can bypass code review and are hard to diff.
- Bad, because credentials for many systems are concentrated in one platform, a high-value target.
- Bad, because deterministic automated testing of flows is limited, and versioning is coarse.
- Bad, because per-tenant variation tends to produce copied flows that drift apart.

### Option 2: full agent framework as the backbone

- Good, because it offers many integrations and patterns out of the box.
- Good, because a community and examples exist for common use cases.
- Bad, because deep abstractions hide the exact prompts and calls, which makes security review and debugging harder.
- Bad, because frequent breaking changes and a large transitive dependency tree raise maintenance and supply-chain risk.
- Bad, because the framework's own model clients would bypass our gateway unless carefully wrapped.

### Option 3: thin code-first layer with MCP for tools

- Good, because every guardrail is code: reviewed in pull requests, covered by tests, enforced in one place.
- Good, because flows run in CI with fake models, so tests are deterministic and free.
- Good, because MCP standardises tool contracts, and each tool server can run with its own least-privilege credentials.
- Good, because the dependency footprint is small and explicit.
- Bad, because we write and maintain more code ourselves, for example retries and conversation state.
- Bad, because non-developers cannot change flows directly; they request changes through configuration or the team.

### Option 4: managed agent platform

- Good, because hosting, scaling and some guardrails are handled by the vendor.
- Good, because it is fast to start.
- Bad, because the tenant isolation model and audit trail are defined by the vendor, not by us.
- Bad, because it couples orchestration to one provider, which conflicts with [ADR 0001](0001-llm-provider-strategy.md).
- Bad, because local and CI testing usually needs the vendor's cloud.

## Security considerations

| Threat | Likelihood and impact | Mitigation | Residual risk |
| --- | --- | --- | --- |
| Prompt injection causes an unauthorised tool call | High / High | Tool allow-list per tenant and role checked in code before execution; retrieved text marked as data; side-effecting tools require human confirmation | Medium: injection cannot be fully prevented, so impact is limited by permissions |
| Confused deputy: tool runs with platform privileges | Medium / High | Tool servers receive the end user's scoped token, never a platform-wide credential | Low |
| Guardrail silently removed by a flow edit | Low / High | Guardrails are code with tests; branch protection and required review on the main branch | Low |
| Malicious or vulnerable dependency | Medium / High | Small dependency set, pinned versions, lock files, automated dependency and vulnerability scanning | Low |
| Model output rendered or executed unsafely | Medium / High | Output validated against schemas before actions; encoded before rendering | Low |

**Data crossing boundaries**: the orchestrator sends prompts only to the gateway, and tool requests only to MCP tool servers. **Secrets**: none in the orchestrator; tool credentials live in each tool server. **Audit**: every decision step (retrieval, tool call, handoff) is a traced span with tenant and user identifiers.

## Cost considerations

Engineering cost is higher at the start than with a low-code platform, roughly a few weeks to reach the same feature set. There are no licence fees, and hosting is part of the existing service footprint. The saving comes later: fewer production incidents, cheap automated tests, and no per-execution pricing at scale.

## Consequences

- **Positive**: security rules are explicit, testable and reviewable; the assistant is provider-neutral; the dependency surface is small.
- **Negative**: more code to own; a framework's ready-made features must sometimes be built by hand.
- **Risks**: the thin layer can grow into an accidental framework. We keep it small by limiting it to the turn flow and pushing integrations into MCP tool servers.

## Validation

- Every tool call path has a test proving a forbidden tool is rejected for a user without permission.
- Adversarial prompt-injection cases are part of the evaluation suite and block release on regression.
- Track lead time for a new tool from request to production; target under one week.
- Revisit if a framework emerges with a stable API, small footprint and first-class support for an external gateway and permission model.
