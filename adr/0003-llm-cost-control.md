# ADR 0003: Control LLM cost with gateway-enforced tenant budgets, model tiering and caching

- **Status**: Accepted
- **Date**: 2026-12-09
- **Deciders**: platform architect, engineering manager, finance partner, security lead
- **Related**: [ADR 0001](0001-llm-provider-strategy.md), [ADR 0002](0002-orchestration-build-vs-buy.md), repository `llm-gateway`

## Context

LLM usage is billed per token, so cost grows with traffic, prompt size and model choice. In a multi-tenant product this creates two risks: total spend that is hard to predict, and one tenant consuming a disproportionate share, whether by legitimate growth, a bug such as a retry loop, or abuse such as a scripted flood of questions.

Cost control is also a security topic. A denial-of-wallet attack, where an attacker drives up spend instead of taking the service down, is a realistic threat for any public chat entry point.

## Decision drivers

- **Predictability**: monthly spend per tenant stays within a known envelope.
- **Fairness and isolation**: one tenant cannot degrade service or budget for others.
- **Abuse resistance**: denial-of-wallet attacks are detected and capped automatically.
- **Quality**: savings must not silently degrade answer quality.
- **Attribution**: every unit of spend maps to a tenant, a feature and a model.

## Considered options

1. Status quo: no technical controls, review the provider bill monthly.
2. Provider-side spend limits and alerts only.
3. Prompt and context optimisation only (shorter prompts, fewer retrieved chunks).
4. Defence in depth at the gateway: per-tenant budgets and rate limits, model tiering by task, response caching, and per-tenant cost metrics, combined with prompt optimisation.

## Decision

Chosen option: **4, defence in depth enforced at the gateway**.

- **Budgets**: each tenant has a monthly token and currency budget, with a soft limit (alert, switch to a cheaper tier) and a hard limit (stop model calls, route to human handoff).
- **Rate limits**: per tenant and per end user, to contain loops and floods.
- **Model tiering**: each feature declares a task tier (for example classification, drafting, complex reasoning); the gateway maps tiers to models, so cheap tasks use cheap models.
- **Caching**: exact-match response caching for deterministic requests, scoped per tenant. Semantic caching is deferred until evaluation proves it does not hurt quality.
- **Attribution**: every call emits cost metrics labelled by tenant, feature, model and tier, visible in a dashboard.

## Pros and cons of the options

### Option 1: status quo, monthly bill review

- Good, because it costs nothing to implement.
- Bad, because problems are discovered weeks after the money is spent.
- Bad, because there is no per-tenant attribution and no protection against abuse.

### Option 2: provider-side limits only

- Good, because it is easy to configure and gives a last-resort cap.
- Bad, because limits are account-wide: one tenant hitting the cap takes the assistant down for everyone.
- Bad, because there is no attribution per tenant or feature.

### Option 3: prompt and context optimisation only

- Good, because it reduces cost per call for everybody, permanently.
- Good, because shorter context often improves latency too.
- Bad, because it does nothing against floods, loops or a single heavy tenant.
- Bad, because aggressive trimming can lower answer quality if not evaluated.

### Option 4: defence in depth at the gateway

- Good, because it protects isolation, predictability and abuse resistance together.
- Good, because tiering and caching reduce spend without code changes in callers.
- Good, because attribution supports pricing decisions, for example usage-based plans per tenant.
- Bad, because the gateway must keep accurate, low-latency usage counters, which adds a data store to the hot path.
- Bad, because caching introduces a cross-request data store that must be tenant-isolated and expire correctly.
- Bad, because wrong tier mapping can reduce quality, so tiers must be covered by evaluation.

Provider-side limits (option 2) and prompt optimisation (option 3) are kept as **complementary** layers: provider limits as a global safety net, prompt optimisation as ongoing engineering hygiene.

## Security considerations

| Threat | Likelihood and impact | Mitigation | Residual risk |
| --- | --- | --- | --- |
| Denial-of-wallet through automated requests | High / High | Per-user and per-tenant rate limits, hard budget limits, anomaly alerts on spend velocity | Low |
| Cache leaks one tenant's answer to another | Medium / Very high | Cache key always includes tenant ID and a hash of the full prompt; no cross-tenant cache; responses with personal data are not cached | Low |
| Cache poisoning | Low / High | Only gateway writes to the cache; entries expire; cache can be purged per tenant | Low |
| Budget bypass by spoofing tenant identity | Low / High | Tenant ID taken from the signed internal header, never from the request body | Low |
| Hard limit used to deny service to a tenant | Medium / Medium | Hard limit degrades to human handoff instead of failing; tenant admins get early warnings at soft limit | Low |

**Data crossing boundaries**: none added; budgets and usage stay inside the platform. **Secrets**: none added. **Audit**: budget changes are logged with who changed them and why; limit breaches generate audit events.

## Cost considerations

Implementation cost is moderate: usage counters, a cache, a configuration model for budgets and tiers, and a dashboard. Expected effect, to be confirmed by measurement: tiering usually yields the largest saving, because most turns in a support flow are simple; caching helps most on repeated FAQ-style questions. The dashboard and alerts are the precondition for any later optimisation, because cost that is not measured cannot be managed.

## Consequences

- **Positive**: spend is predictable and attributable; abuse is capped automatically; product can build usage-based pricing.
- **Negative**: gateway complexity grows; budget and tier configuration needs an owner.
- **Risks**: tier mappings drift as models change. Every model change goes through the evaluation suite before it is mapped to a tier.

## Validation

- Load test: a simulated flood from one tenant is throttled without affecting another tenant's latency or budget.
- Dashboard shows cost per tenant, feature and model, reconciled monthly against provider invoices within an agreed tolerance.
- Evaluation suite runs per tier; a tier change that drops quality below the gate is rejected.
- Revisit when monthly spend or provider pricing changes by an order of magnitude.
