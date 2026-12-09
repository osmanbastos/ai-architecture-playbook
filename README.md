# AI Architecture Playbook

[![docs-ci](https://github.com/osmanbastos/ai-architecture-playbook/actions/workflows/docs-ci.yml/badge.svg)](https://github.com/osmanbastos/ai-architecture-playbook/actions/workflows/docs-ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Architecture decisions and trade-offs for building a secure, multi-tenant LLM assistant, written the way they are made in practice: one decision per record, at least three options considered, and an explicit security analysis every time.

## The problem

Teams adding LLM features to a product face the same questions over and over: which model provider, whether to build orchestration or buy a platform, how to keep spend under control, how to isolate tenants, how to know the answers are good. The answers are usually made implicitly and lost in chat threads.

This playbook makes those decisions explicit for one concrete, fictional system, the **ExampleCo Support Assistant** described in [docs/context.md](docs/context.md), so each trade-off is grounded in real constraints instead of generic advice.

## Security first

Security is a design input here, not a review step at the end:

- Every ADR has a mandatory **Security considerations** section with threats, mitigations and residual risk.
- The diagrams show **trust boundaries**, and each boundary crossing is analysed.
- A shared [security posture](docs/context.md#security-posture-applies-to-every-adr) applies to every decision: tenant isolation, least privilege for the model, model output treated as untrusted, prompt injection assumed, data minimised before egress.
- The repository itself follows the same rules: see [SECURITY.md](SECURITY.md).

## Architecture at a glance

```mermaid
C4Context
  title System context: ExampleCo Support Assistant

  Person(endUser, "End user", "Customer of a tenant")
  Person(agent, "Support agent", "Tenant employee, handles handoffs")

  Enterprise_Boundary(platform, "ExampleCo platform (trusted zone)") {
    System(assistant, "Support Assistant", "RAG answers, drafts, scoped tools, human handoff")
    System(supportPlatform, "Support platform", "Tickets, conversations, tenants")
  }

  Boundary(thirdParty, "Third-party zone") {
    System_Ext(llm, "Hosted LLM providers", "Primary and fallback")
  }

  System_Ext(tenantSystems, "Tenant business systems", "Order and account APIs")

  Rel(endUser, assistant, "Chats with", "HTTPS")
  Rel(agent, supportPlatform, "Works handoffs in", "HTTPS, OIDC")
  Rel(supportPlatform, assistant, "Routes conversations", "mTLS")
  Rel(assistant, llm, "Redacted prompts via gateway", "HTTPS")
  Rel(assistant, tenantSystems, "Tools with user scope", "HTTPS")
```

More detail:

- [C4 level 1: system context with trust-boundary analysis](docs/diagrams/c4-context.md)
- [C4 level 2: containers and the repository that implements each one](docs/diagrams/c4-container.md)

## Decisions

| ADR | Decision |
| --- | --- |
| [0001](adr/0001-llm-provider-strategy.md) | Use a provider-agnostic gateway with a primary and a fallback LLM provider |
| [0002](adr/0002-orchestration-build-vs-buy.md) | Build a thin code-first orchestration layer instead of a low-code platform or a heavy framework |
| [0003](adr/0003-llm-cost-control.md) | Control LLM cost with gateway-enforced tenant budgets, model tiering and caching |
| [0004](adr/0004-multi-tenancy-model.md) | Pool tenants on shared services with defence-in-depth isolation, and offer a dedicated data plane as a tier |
| [0005](adr/0005-evaluation-strategy.md) | Gate releases on a layered evaluation suite: retrieval metrics, calibrated LLM-as-judge and adversarial security tests |

The full index is in [adr/README.md](adr/README.md). New records start from the [template](adr/0000-template.md).

## How to read this repository

1. [docs/context.md](docs/context.md): the fictional system and its constraints (5 minutes).
2. The two C4 diagrams.
3. The ADRs in order: each one builds on the previous.

## Quick start

This repository is documentation only, so there is nothing to run. To check it locally the same way CI does:

```bash
npx markdownlint-cli2@0.24.2 "**/*.md"
```

GitHub renders the Mermaid diagrams natively.

## Quality bar

| Item | Where |
| --- | --- |
| Architecture diagrams as code | [docs/diagrams](docs/diagrams) (Mermaid C4) |
| ADRs with alternatives considered | [adr](adr) |
| CI with status badge | [docs-ci workflow](.github/workflows/docs-ci.yml): markdown lint, em dash guard, link check, secret scan |
| Security note | [SECURITY.md](SECURITY.md) and a section in every ADR |
| Cost note | A section in every ADR, and [ADR 0003](adr/0003-llm-cost-control.md) |
| Tests, observability, OpenAPI, `docker compose up` | Not applicable to a Markdown-only repository; see the implementation repositories below |

## Related repositories

| Repository | Implements |
| --- | --- |
| `rag-eval-lab` | Retrieval, golden test set, quality gates in CI |
| `llm-gateway` | ADR 0001 and ADR 0003: provider abstraction, budgets, rate limits, fallback |
| `event-driven-hexagonal-reference` | Outbox, sagas, idempotent consumers for handoff and audit events |
| `mcp-agent-toolkit` | ADR 0002: MCP tools, guardrails, permissions, human handoff |

## Trade-offs and what I would do next

- **One fictional system** keeps decisions concrete, at the price of being less general. The context document states the constraints, so readers can judge when a decision would not transfer to their case.
- **Mermaid instead of Structurizr**: renders on GitHub with no tooling, but C4 support in Mermaid is still limited in layout control. If the model grows, I would move to Structurizr DSL and generate the diagrams.
- **Next**: a dedicated threat model of the assistant (STRIDE per container, plus the OWASP Top 10 for LLM applications as a checklist).
- **Later**: long-form trade-off write-ups in `docs/tradeoffs/`, and a decision log that links each ADR to the code that implements it in the other repositories.

## Contributing

Every change must be documented: a changelog entry, a complete pull request description and, for decisions, an ADR. See [CONTRIBUTING.md](CONTRIBUTING.md) and [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE)
