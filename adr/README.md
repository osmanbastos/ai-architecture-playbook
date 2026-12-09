# Architecture decision records

Each record captures one significant decision for the [ExampleCo Support Assistant](../docs/context.md): the context, the options considered, the choice, and its consequences. Records are immutable once accepted. To change a decision, write a new ADR that supersedes the old one.

## Index

| ADR | Title | Status |
| --- | --- | --- |
| [0001](0001-llm-provider-strategy.md) | Use a provider-agnostic gateway with a primary and a fallback LLM provider | Accepted |
| [0002](0002-orchestration-build-vs-buy.md) | Build a thin code-first orchestration layer instead of adopting a low-code platform or a heavy framework | Accepted |
| [0003](0003-llm-cost-control.md) | Control LLM cost with gateway-enforced tenant budgets, model tiering and caching | Accepted |
| [0004](0004-multi-tenancy-model.md) | Pool tenants on shared services with defence-in-depth isolation, and offer a dedicated data plane as a tier | Accepted |
| [0005](0005-evaluation-strategy.md) | Gate releases on a layered evaluation suite: retrieval metrics, calibrated LLM-as-judge and adversarial security tests | Accepted |

## How to add a record

1. Copy [0000-template.md](0000-template.md) to `NNNN-short-title.md` using the next free number.
2. Fill in every section. The **Security considerations** section is mandatory.
3. List at least three considered options, including "do nothing" or "status quo" when it is realistic.
4. Open a pull request with status `Proposed`. Change it to `Accepted` when it is merged.
5. Add the record to the index above.
