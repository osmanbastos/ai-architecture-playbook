# C4 level 1: system context

The Support Assistant inside the ExampleCo platform, the people who use it, and the external systems it depends on. Dashed boundaries mark trust zones: anything that crosses a boundary is authenticated, encrypted and minimised.

```mermaid
C4Context
  title System context: ExampleCo Support Assistant

  Boundary(tenantZone, "Tenant zone (untrusted clients)") {
    Person(endUser, "End user", "Customer of a tenant, asks questions in the chat widget")
    Person(agent, "Support agent", "Tenant employee, reviews drafts and takes over handoffs")
    Person(tenantAdmin, "Tenant admin", "Configures knowledge sources, tools and budgets")
  }

  Enterprise_Boundary(platform, "ExampleCo platform (trusted zone)") {
    System(assistant, "Support Assistant", "Answers from tenant knowledge, drafts replies, calls tools, hands off to humans")
    System(supportPlatform, "Support platform", "Existing ticketing, conversations and tenant management")
    Person(operator, "Platform operator", "ExampleCo engineer, monitors cost, quality and incidents")
  }

  Boundary(thirdParty, "Third-party zone (external providers)") {
    System_Ext(llmHosted, "Hosted LLM providers", "Primary and fallback model APIs")
    System_Ext(idp, "Identity provider", "OIDC sign-in for agents and admins")
  }

  System_Ext(tenantSystems, "Tenant business systems", "Order and account APIs exposed as tools")

  Rel(endUser, assistant, "Chats with", "HTTPS")
  Rel(agent, supportPlatform, "Works tickets in", "HTTPS, OIDC")
  Rel(tenantAdmin, supportPlatform, "Configures", "HTTPS, OIDC")
  Rel(supportPlatform, assistant, "Routes conversations, tenant config", "Internal API, mTLS")
  Rel(assistant, llmHosted, "Sends redacted prompts", "HTTPS, API key from vault")
  Rel(assistant, tenantSystems, "Calls scoped tools", "HTTPS, per-tenant credentials")
  Rel(supportPlatform, idp, "Authenticates users", "OIDC")
  Rel(operator, assistant, "Observes metrics, traces, evals")

  UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

## Security reading of this diagram

| Boundary crossing | Main threat | Mitigation |
| --- | --- | --- |
| End user to assistant | Prompt injection, abuse, data exfiltration through crafted questions | Input limits, rate limits per tenant and user, injection-aware prompting, output filtering |
| Assistant to hosted LLM | Personal data leaving the platform, provider retention | Redaction before egress, zero-retention agreements where available, provider keys in a secrets manager |
| Assistant to tenant systems | Confused deputy: the model acting with more rights than the user | Tools run with the end user's scope, allow-list per tenant, human confirmation for side effects |
| Support platform to assistant | Tenant spoofing | Tenant identity propagated from the authenticated session over mTLS, never taken from the payload |
