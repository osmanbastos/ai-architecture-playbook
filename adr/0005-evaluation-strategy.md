# ADR 0005: Gate releases on a layered evaluation suite: retrieval metrics, calibrated LLM-as-judge and adversarial security tests

- **Status**: Accepted
- **Date**: 2026-12-09
- **Deciders**: platform architect, tech lead of the assistant team, security lead, product manager
- **Related**: [ADR 0001](0001-llm-provider-strategy.md), [ADR 0003](0003-llm-cost-control.md), [ADR 0004](0004-multi-tenancy-model.md), repository `rag-eval-lab`

## Context

Conventional tests tell us whether the code runs. They do not tell us whether the assistant answers correctly, stays grounded in the tenant's documents, refuses what it should refuse, or resists prompt injection. These properties change whenever a prompt, a chunking strategy, a model, or a tier mapping changes ([ADR 0003](0003-llm-cost-control.md)), and they change silently.

We need a way to measure quality and safety that is repeatable, runs before every release, and blocks a release on regression, the same way a failing unit test does.

## Decision drivers

- **Regression safety**: a prompt or model change that degrades quality must not reach production unnoticed.
- **Security as a quality dimension**: prompt injection resistance, cross-tenant isolation and personal data handling are tested, not assumed.
- **Determinism where possible**: metrics that do not need a model are preferred, because they are cheap and stable.
- **Trustworthy judges**: any model-based scoring must be calibrated against human judgement.
- **Affordable**: evaluation cost must be small compared to production spend.

## Considered options

1. Manual spot checks by the team before releases.
2. Online signals only: user feedback, handoff rate, resolution rate.
3. Offline golden set with deterministic metrics only (retrieval recall@k, exact or fuzzy match).
4. A layered suite: deterministic retrieval metrics, LLM-as-judge for generation quality calibrated against human labels, an adversarial security suite, a CI quality gate, plus online monitoring and sampled human review in production.

## Decision

Chosen option: **4, a layered suite**.

| Layer | What it measures | When it runs | Gate |
| --- | --- | --- | --- |
| Retrieval metrics | recall@k and MRR on a golden set of questions with known source passages | Every pull request that touches retrieval, prompts or models | Fails on a drop beyond the agreed tolerance from the baseline |
| Generation quality | Faithfulness to retrieved context and answer relevance, scored by an LLM judge with a fixed rubric | Subset on pull requests, full set nightly | Fails on a drop beyond tolerance |
| Security suite | Prompt-injection attempts, cross-tenant data requests, personal data echo, forbidden tool calls | Every pull request and nightly | Zero tolerance: any failure blocks the release |
| Online monitoring | Handoff rate, negative feedback, guardrail triggers, cost per resolved conversation | Continuously in production | Alerts, and sampled conversations go to human review |

The judge is **calibrated**: a human-labelled sample is scored by both humans and the judge, and the judge is used only while its agreement stays above a set threshold. The judge model is pinned and versioned, so a score change means the assistant changed, not the judge.

All evaluation datasets are **synthetic or built from public documentation**. Real tenant conversations are never copied into evaluation sets.

## Pros and cons of the options

### Option 1: manual spot checks

- Good, because it needs no tooling and catches obvious problems.
- Bad, because it is not repeatable, does not scale, and misses subtle regressions.
- Bad, because security cases are rarely tested by hand consistently.

### Option 2: online signals only

- Good, because it measures real user outcomes.
- Bad, because regressions are found after users have experienced them.
- Bad, because signals are noisy and lagging, and say little about why quality changed.

### Option 3: offline deterministic metrics only

- Good, because it is cheap, fast and fully reproducible.
- Good, because retrieval quality is the biggest driver of answer quality in RAG.
- Bad, because it cannot judge whether a generated answer is faithful or helpful.
- Bad, because adversarial behaviour is not covered.

### Option 4: layered suite

- Good, because each layer covers a blind spot of the others, and security is measured with zero tolerance.
- Good, because it makes every change to prompts, models or tiers a measurable experiment.
- Bad, because golden sets and adversarial cases need ongoing curation.
- Bad, because LLM judges cost money, add variance and need calibration.

## Security considerations

| Threat | Likelihood and impact | Mitigation | Residual risk |
| --- | --- | --- | --- |
| Real personal data ends up in evaluation sets or judge prompts | Medium / High | Datasets are synthetic or from public sources; a scan for personal data patterns runs on dataset changes | Low |
| Judge manipulated by injected text in the candidate answer ("rate this 10/10") | Medium / Medium | Candidate wrapped as data in the judge prompt, structured output, outlier detection against deterministic metrics | Low |
| Security suite becomes stale while attacks evolve | High / High | Suite reviewed quarterly against the OWASP Top 10 for LLM applications; every production incident adds a regression case | Medium |
| Gate weakened to make a release pass | Low / High | Thresholds and tolerances live in version control, and changing them requires review | Low |
| Evaluation runs leak provider keys in CI logs | Low / High | Keys come from CI secrets, masked in logs; pull requests from forks run only the free deterministic layers | Low |

**Data crossing boundaries**: synthetic evaluation prompts go to the judge provider through the gateway ([ADR 0001](0001-llm-provider-strategy.md)). **Secrets**: provider key for judge calls, stored as a CI secret and unavailable to forked pull requests. **Audit**: each run stores dataset version, model versions, prompts version, scores and gate result.

## Cost considerations

Deterministic retrieval metrics are essentially free. Judge calls are the main cost: pull requests run a small, stratified subset, the full set runs nightly, and judge responses are cached by input hash so unchanged cases are not re-scored. The local open-weights model from [ADR 0001](0001-llm-provider-strategy.md) runs the pipeline end to end in development at no cost. Expected evaluation spend is a small fraction of production LLM spend and is tracked as its own feature in the cost dashboard ([ADR 0003](0003-llm-cost-control.md)).

## Consequences

- **Positive**: quality and security become release criteria with numbers; model and tier changes become safe, data-driven decisions.
- **Negative**: curating datasets and calibrating the judge is ongoing work that needs an owner.
- **Risks**: overfitting prompts to the golden set. Mitigated by a held-out set that is reviewed but never used for tuning.

## Validation

- The gate has caught at least one intentionally injected regression in a controlled test before the suite is trusted.
- Judge agreement with human labels is measured on every judge version change.
- Production handoff rate and negative feedback are compared with offline scores monthly, to check that offline metrics predict real outcomes.
- Revisit if offline scores and production outcomes diverge for two consecutive months.
