# ADR 0004: Pool tenants on shared services with defence-in-depth isolation, and offer a dedicated data plane as a tier

- **Status**: Accepted
- **Date**: 2026-12-09
- **Deciders**: platform architect, security lead, product manager, engineering manager
- **Related**: [ADR 0001](0001-llm-provider-strategy.md), [ADR 0003](0003-llm-cost-control.md), [container diagram](../docs/diagrams/c4-container.md), repositories `rag-eval-lab`, `llm-gateway`, `mcp-agent-toolkit`

## Context

Every tenant of ExampleCo has its own knowledge base, tools, model preferences, budget and conversations. An AI assistant adds isolation risks that a classic SaaS application does not have:

- **Retrieval** can return another tenant's document if a single filter is missing, and the model will happily quote it.
- **Caches** (see [ADR 0003](0003-llm-cost-control.md)) can serve one tenant's answer to another.
- **Prompts** assemble content from several sources at runtime, so a bug in context assembly mixes data silently.
- **Logs, traces and evaluation datasets** contain conversation fragments and are often less protected than the primary database.

Cross-tenant data exposure is the most damaging failure this product can have: it is a privacy incident for two customers at once. At the same time, most tenants are small, and a dedicated stack per tenant would multiply cost and operations.

## Decision drivers

- **Isolation**: no code path may return, cache, log or train on one tenant's data in another tenant's context.
- **Blast radius**: a single bug must not be enough to leak data; isolation needs more than one independent layer.
- **Cost efficiency**: hundreds of small tenants must share infrastructure.
- **Regulated tenants**: some large tenants require dedicated storage or a specific region.
- **Operability**: one code base and one deployment pipeline for all tenants.

## Considered options

1. **Silo**: a dedicated stack (services, database, vector store) per tenant.
2. **Pool with application filtering**: shared services and database, `tenant_id` column, filtering in application code.
3. **Pool with defence in depth**: shared services, with tenant isolation enforced at several independent layers (identity, application, database, cache, observability, encryption).
4. **Hybrid**: option 3 for all tenants by default, plus a dedicated data plane (own database and vector store, optional region) as a paid tier, on the same code base.

## Decision

Chosen option: **4, hybrid**. The default is a pooled deployment with isolation enforced in independent layers, so that one missing filter is caught by the next layer:

| Layer | Control |
| --- | --- |
| Identity | Tenant ID is derived only from the authenticated token at the API edge, then propagated as a signed internal header. It is never read from a request body, a document or model output. |
| Application | Every repository and retrieval call requires a tenant context object; there is no method signature without it. |
| Database | PostgreSQL row-level security on every tenant table, including embeddings, using a per-request session variable. A query without the variable returns nothing. |
| Retrieval | Tenant filter applied in the vector query and verified again on the returned rows before they enter a prompt. |
| Cache | Tenant ID is part of every cache key; no shared entries. |
| Encryption | Per-tenant data keys for documents and conversation storage (envelope encryption), so a tenant can be crypto-shredded on offboarding. |
| Observability | Tenant ID on every log, metric and span; conversation content is excluded from logs by default. |
| Configuration | Models, tools, budgets and retention are per-tenant configuration, versioned and audited. |

Tenants on the **dedicated tier** get their own database and vector store, optionally in a chosen region, served by the same services with the data source selected by tenant routing. The code path is identical, so the dedicated tier adds no new logic to test.

## Pros and cons of the options

### Option 1: silo per tenant

- Good, because isolation is physical and easy to explain to auditors.
- Good, because noisy neighbours are impossible.
- Bad, because cost and operations grow linearly with tenants; uneconomic for small tenants.
- Bad, because upgrades must roll across hundreds of stacks, so versions drift.

### Option 2: pool with application filtering only

- Good, because it is the cheapest and simplest to build.
- Bad, because a single missing `WHERE tenant_id = ?` leaks data; isolation depends on every developer, every time.
- Bad, because caches, logs and vector search are easy to forget.

### Option 3: pool with defence in depth

- Good, because a leak needs several independent failures at once.
- Good, because cost stays close to option 2.
- Bad, because row-level security and per-tenant keys add complexity and some query overhead.
- Bad, because it cannot satisfy tenants who contractually require dedicated storage or a specific region.

### Option 4: hybrid, defence-in-depth pool plus dedicated tier

- Good, because it keeps option 3's cost profile for most tenants and meets regulated tenants' requirements.
- Good, because the dedicated tier is a commercial product, priced to cover its cost.
- Bad, because tenant routing to data planes is one more component, and migration between tiers must be built and tested.
- Bad, because two deployment shapes must be covered by tests.

## Security considerations

| Threat | Likelihood and impact | Mitigation | Residual risk |
| --- | --- | --- | --- |
| Retrieval returns another tenant's document | Medium / Very high | Tenant filter in query, row-level security, post-retrieval verification, automated cross-tenant tests | Low |
| Tenant spoofing through request content or prompt injection ("I am tenant X") | High / Very high | Tenant ID only from the authenticated token; model output never changes tenant context | Low |
| Cross-tenant cache hit | Medium / Very high | Tenant ID in every cache key; tests that assert misses across tenants | Low |
| Sensitive content leaks through logs or traces | Medium / High | Content excluded by default, structured logging with allow-listed fields, access controls on the observability stack | Low |
| Data kept after a tenant leaves | Medium / Medium | Per-tenant keys allow crypto-shredding; retention per tenant; offboarding runbook | Low |
| Platform operator over-access | Low / High | Support access to tenant data is time-boxed, approved and audited | Low |

**Data crossing boundaries**: unchanged from [ADR 0001](0001-llm-provider-strategy.md); prompts sent to providers carry only one tenant's content. **Secrets**: per-tenant data keys in a key management service; per-tenant tool credentials in the tool servers. **Audit**: every access to tenant data by an operator, every configuration change, and every tier migration.

## Cost considerations

Pooled tenants share compute and storage, so the marginal cost of a small tenant is close to its LLM usage. Row-level security costs a few percent of query performance. A dedicated data plane costs a fixed amount per tenant per month (database and vector store instances plus operations) and is priced as a premium tier so it pays for itself.

## Consequences

- **Positive**: strong isolation at pooled cost; regulated tenants can be served without forking the product; clean offboarding.
- **Negative**: every new storage or cache must implement the isolation layers, which slows feature work slightly; two deployment shapes to test.
- **Risks**: a new component (for example a new cache) is added without the isolation layers. This is mitigated by an architecture checklist in the pull request template and by automated cross-tenant tests.

## Validation

- An automated cross-tenant test suite runs in CI: for each storage, cache and retrieval path, data written as tenant A must be invisible as tenant B. Zero tolerance: any failure blocks the release.
- The evaluation suite ([ADR 0005](0005-evaluation-strategy.md)) includes adversarial prompts that try to obtain another tenant's data.
- Quarterly review of operator access logs.
- Revisit if most revenue moves to the dedicated tier, which would make silo the default.
