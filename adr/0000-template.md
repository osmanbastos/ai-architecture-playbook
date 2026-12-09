# ADR NNNN: Short title in the imperative, for example "Route all LLM calls through a gateway"

- **Status**: Proposed | Accepted | Deprecated | Superseded by ADR NNNN (link to the superseding record)
- **Date**: YYYY-MM-DD
- **Deciders**: roles, not names (for example "platform architect, security lead")
- **Related**: links to other ADRs, diagrams or repositories

## Context

What is the problem, and why does it need a decision now? Describe the forces at play: business needs, technical constraints, team skills, regulations. Refer to [the reference context](../docs/context.md) instead of repeating it.

## Decision drivers

- Driver 1, for example "no tenant can see another tenant's data"
- Driver 2
- Driver 3

## Considered options

1. Option A
2. Option B
3. Option C

## Decision

Chosen option: **Option X**, because it best satisfies drivers 1 and 3 while keeping the cost of driver 2 acceptable. State the decision in one or two sentences first, then the details.

## Pros and cons of the options

### Option A

- Good, because ...
- Bad, because ...

### Option B

- Good, because ...
- Bad, because ...

### Option C

- Good, because ...
- Bad, because ...

## Security considerations

This section is mandatory. "Not applicable" is accepted only with a one-line justification.

| Threat | Likelihood and impact | Mitigation | Residual risk |
| --- | --- | --- | --- |
| For example: prompt injection through retrieved content | High / High | Treat retrieved text as data, tool allow-list | Low |

Also state: which data crosses which trust boundary, which secrets are involved and where they live, and what is logged for audit.

## Cost considerations

Expected order of magnitude, main cost drivers, and how cost is observed and capped.

## Consequences

- **Positive**: what becomes easier.
- **Negative**: what becomes harder, and the debt we accept.
- **Risks**: what could make this decision wrong.

## Validation

How we will know the decision works: metrics, tests, evaluation runs, review dates. Include the trigger that would make us revisit it.
