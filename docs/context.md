# Reference context: ExampleCo Support Assistant

All decisions in this playbook are made for one fictional system, so that trade-offs are concrete instead of abstract. ExampleCo and everything about it is invented. Any resemblance to a real company is unintended.

## The company

ExampleCo sells a customer-support platform to other businesses. Each business that buys it is a **tenant**. Tenants range from small shops with a few hundred conversations a month to large retailers with hundreds of thousands.

## The product being designed

ExampleCo wants to add the **Support Assistant**, an AI capability inside its platform that:

1. Answers end-user questions from the tenant's own knowledge base (retrieval-augmented generation).
2. Drafts replies for the tenant's human support agents.
3. Calls a small set of tools on behalf of the user, such as looking up an order status or opening a ticket.
4. Hands the conversation over to a human when it is unsure, when the user asks, or when policy requires it.

## Constraints that drive the decisions

| Constraint | Detail |
| --- | --- |
| Multi-tenancy | Data, configuration, budgets and model choices are per tenant. No tenant may ever see another tenant's data. |
| Security and privacy | Conversations may contain personal data. It must be minimised before leaving the platform, encrypted in transit and at rest, and retained only as long as needed. |
| Cost | LLM spend must be predictable and attributable to a tenant and a feature. A single tenant must not be able to exhaust the shared budget. |
| Reliability | The assistant degrades gracefully: if a model provider is down, the conversation falls back to another model or to a human. |
| Quality | Answer quality is measured continuously, and a quality regression blocks a release just like a failing test. |
| Team | A small platform team of backend engineers, fluent in Java and Python, with limited dedicated ML staff. |

## Security posture (applies to every ADR)

- **Zero trust between tenants**: tenant identity is derived from the authenticated session, never from request content or model output.
- **Least privilege for the model**: the LLM can only call tools that the current tenant and user are allowed to use, with the user's permissions, not the platform's.
- **Model output is untrusted input**: it is validated before it triggers any action and encoded before it is rendered.
- **Prompt injection is assumed**: retrieved documents and user messages are treated as data, never as instructions with authority.
- **Data minimisation at egress**: personal data is redacted or tokenised before a prompt leaves the platform boundary towards a third-party provider.
- **Secrets never live in code or prompts**: provider keys are held in a secrets manager and injected at runtime.
- **Everything is auditable**: every model call, tool call and handoff is logged with tenant, user, cost and outcome, without storing raw sensitive content by default.

## Where each part is implemented

| Capability | Repository |
| --- | --- |
| Architecture decisions | `ai-architecture-playbook` (this repository) |
| Retrieval and quality evaluation | `rag-eval-lab` |
| Provider abstraction, budgets, rate limits, fallback | `llm-gateway` |
| Reliable asynchronous integration patterns | `event-driven-hexagonal-reference` |
| Tools, guardrails, permissions, human handoff | `mcp-agent-toolkit` |
