# C4 level 2: containers

The main building blocks of the Support Assistant and the repository in this showcase that implements each one.

```mermaid
C4Container
  title Containers: ExampleCo Support Assistant

  Person(endUser, "End user")
  System_Ext(supportPlatform, "Support platform", "Conversations, tenants, handoff queue")

  Container_Boundary(assistant, "Support Assistant") {
    Container(api, "Assistant API", "Python, FastAPI", "Entry point, authN/Z, tenant resolution, input validation")
    Container(orchestrator, "Orchestrator and guardrails", "Python, MCP", "Plans the turn, enforces tool permissions, decides handoff")
    Container(retrieval, "Retrieval service", "Python, pgvector", "Tenant-scoped search over the knowledge base")
    Container(gateway, "LLM gateway", "Java 17, Spring Boot", "Provider abstraction, budgets, rate limits, caching, fallback, redaction")
    Container(tools, "Tool server", "MCP server", "Scoped adapters to tenant business systems")
    ContainerDb(db, "Platform database", "PostgreSQL", "Tenant config, budgets, embeddings with row-level security")
    ContainerQueue(bus, "Event bus", "RabbitMQ", "Handoff and audit events via outbox")
    Container(obs, "Observability", "OpenTelemetry, Prometheus, Grafana, Langfuse", "Metrics, traces, cost and quality dashboards")
  }

  System_Ext(llm, "Hosted LLM providers")
  System_Ext(tenantSystems, "Tenant business systems")

  Rel(endUser, api, "Sends message", "HTTPS")
  Rel(api, orchestrator, "Delegates turn", "In-process or gRPC")
  Rel(orchestrator, retrieval, "Searches tenant knowledge")
  Rel(orchestrator, gateway, "Requests completion", "HTTPS, tenant header signed")
  Rel(orchestrator, tools, "Invokes allowed tools", "MCP")
  Rel(retrieval, db, "Reads embeddings", "SQL, RLS by tenant")
  Rel(gateway, db, "Reads budgets, writes usage", "SQL")
  Rel(gateway, llm, "Calls model", "HTTPS")
  Rel(tools, tenantSystems, "Calls with user scope", "HTTPS")
  Rel(orchestrator, bus, "Publishes handoff and audit events", "AMQP")
  Rel(bus, supportPlatform, "Delivers handoffs", "AMQP")
  Rel(gateway, obs, "Cost and latency metrics", "OTLP")
  Rel(orchestrator, obs, "Traces and eval scores", "OTLP")

  UpdateLayoutConfig($c4ShapeInRow="4", $c4BoundaryInRow="1")
```

## Container to repository map

| Container | Repository | Security responsibilities |
| --- | --- | --- |
| Assistant API | `mcp-agent-toolkit` | Authentication, tenant resolution from token, input size and content limits |
| Orchestrator and guardrails | `mcp-agent-toolkit` | Tool allow-list, prompt-injection handling, output validation, human handoff |
| Retrieval service | `rag-eval-lab` | Tenant filter enforced in the query layer and by row-level security |
| LLM gateway | `llm-gateway` | Secrets isolation, redaction before egress, per-tenant budgets and rate limits |
| Tool server | `mcp-agent-toolkit` | Least-privilege credentials, confirmation for side-effecting tools |
| Event bus | `event-driven-hexagonal-reference` | Idempotent consumers, dead-letter handling, no sensitive payloads in events |
| Observability | all | Structured audit trail without raw sensitive content by default |
