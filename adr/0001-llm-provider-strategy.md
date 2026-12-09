# ADR 0001: Use a provider-agnostic gateway with a primary and a fallback LLM provider

- **Status**: Accepted
- **Date**: 2026-12-09
- **Deciders**: platform architect, security lead, engineering manager
- **Related**: [ADR 0003](0003-llm-cost-control.md), [container diagram](../docs/diagrams/c4-container.md), repository `llm-gateway`

## Context

The Support Assistant needs large language models for answering, drafting and tool selection. The model market changes every few months: prices drop, new models outperform old ones, providers have outages, and terms on data retention differ. ExampleCo's tenants include businesses with strict privacy expectations, and some of them ask where their data is processed.

We must decide how the platform consumes models: which providers, and through what integration shape. Calls originate from several services (orchestrator, drafting, evaluation), so the decision affects every team.

## Decision drivers

- **Security and privacy**: personal data must be minimised before leaving the platform, provider keys must never reach application services, and every call must be auditable per tenant.
- **Resilience**: a provider outage must not take the assistant down.
- **Freedom to switch**: changing model or provider should be configuration, not a rewrite.
- **Cost visibility**: spend must be attributable per tenant and feature (see [ADR 0003](0003-llm-cost-control.md)).
- **Team capacity**: a small platform team cannot operate GPU infrastructure in production.

## Considered options

1. Single hosted provider, called directly from each service through its SDK.
2. A cloud marketplace offering several models under one cloud account and contract.
3. Self-hosted open-weights models on our own infrastructure.
4. An internal LLM gateway with a provider abstraction, one primary hosted provider and one fallback, plus a local open-weights model for development and CI.

## Decision

Chosen option: **4, an internal provider-agnostic gateway**. All model traffic goes through the gateway, which holds the provider credentials, applies redaction, enforces tenant budgets and rate limits, and fails over from the primary to the fallback provider. Application services never call a provider directly and never see a provider key. A local open-weights model served by Ollama backs development, tests and CI, so no real data or paid calls are needed outside production.

A cloud marketplace (option 2) can still sit **behind** the gateway as one of its providers if a tenant requires processing in a specific cloud region. The gateway is the decision; the marketplace is an implementation detail.

## Pros and cons of the options

### Option 1: single provider, direct SDK calls

- Good, because it is the fastest way to ship a first version.
- Good, because it uses the provider's newest features immediately.
- Bad, because every service holds a provider key, which multiplies the secret's blast radius.
- Bad, because redaction, budgets and audit logging must be reimplemented in every service, and will drift.
- Bad, because an outage of that provider is an outage of the assistant.
- Bad, because switching provider means changing code in every service.

### Option 2: cloud marketplace

- Good, because several models are available under one contract, one bill and existing cloud IAM.
- Good, because regional processing and private networking are easier to guarantee.
- Bad, because newest models and features often arrive later than on the provider's own API.
- Bad, because it ties the platform to one cloud vendor's APIs and quotas.
- Neutral, because it still does not solve per-tenant budgets, redaction or audit by itself.

### Option 3: self-hosted open-weights models

- Good, because data never leaves our infrastructure, which is the strongest privacy story.
- Good, because cost per token can be low at high, steady volume.
- Bad, because GPU capacity planning, serving, patching and scaling are a new operational discipline the team does not have.
- Bad, because quality on complex reasoning and tool use usually lags the best hosted models.
- Bad, because the model supply chain (weights provenance, licences) becomes our responsibility.

### Option 4: internal gateway with primary, fallback and local model

- Good, because there is one choke point for security controls: secrets, redaction, allow-listed models, audit.
- Good, because failover and provider switching are configuration changes.
- Good, because cost and latency metrics are uniform across providers.
- Good, because development and CI run against a local model with no secrets and no real data.
- Bad, because the gateway is a new critical-path component that must be highly available.
- Bad, because the abstraction trails provider-specific features; we accept a lowest-common-denominator API plus explicit, opt-in extensions.
- Bad, because it adds a network hop, typically a few milliseconds, negligible next to model latency.

## Security considerations

| Threat | Likelihood and impact | Mitigation | Residual risk |
| --- | --- | --- | --- |
| Provider key leaked from an application service | Medium / High | Keys live only in the gateway, loaded from a secrets manager at runtime, rotated on a schedule | Low |
| Personal data sent to a third-party provider | High / High | Redaction and tokenisation in the gateway before egress; providers chosen with zero or limited retention terms | Medium: redaction is probabilistic, so prompts are also minimised at the source |
| Tenant A's traffic billed or logged as tenant B | Low / High | Tenant identity comes from a signed internal header set by the API layer, never from the prompt | Low |
| Unapproved model used for a tenant with restrictions | Medium / Medium | Per-tenant model allow-list enforced by the gateway | Low |
| Gateway compromise exposes all traffic | Low / Very high | Minimal attack surface, no public ingress, mTLS from callers, least-privilege runtime, dependency scanning | Low |
| Response tampering or provider spoofing | Low / High | TLS with certificate validation to provider endpoints, egress allow-list | Low |

**Data crossing boundaries**: redacted prompts and completions cross from the platform zone to the third-party zone. **Secrets**: provider API keys, held only by the gateway. **Audit**: tenant, user, feature, model, token counts, cost, latency and outcome for every call; prompt and completion bodies are not stored by default and can be enabled per tenant for debugging with a time limit.

## Cost considerations

The gateway itself is cheap to run (a few small instances). It reduces model spend indirectly: it makes routing to cheaper models, caching and budget enforcement possible. Running two providers means two contracts but no fixed cost if both are pay-per-use. See [ADR 0003](0003-llm-cost-control.md).

## Consequences

- **Positive**: security controls are implemented and audited once; provider changes are cheap; local development needs no secrets.
- **Negative**: the gateway must be built, operated and kept highly available; new provider features need an explicit extension in the abstraction.
- **Risks**: if fallback behaviour is not tested regularly it will fail when needed. Prompts tuned for the primary model may perform worse on the fallback, which the evaluation suite must cover.

## Validation

- Chaos test in staging: block the primary provider and verify fallback within the latency budget.
- Evaluation suite runs against both primary and fallback models; both must pass the quality gate.
- Static check in CI: no provider SDK or provider key reference outside the gateway codebase.
- Revisit if a single provider covers all regions, prices and privacy terms we need, or if volume justifies self-hosting.
