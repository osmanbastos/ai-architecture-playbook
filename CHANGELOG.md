# Changelog

All notable changes to this repository are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html): a new or superseded ADR is a minor version, corrections are a patch.

## [Unreleased]

### Added

- Reference context for the fictional ExampleCo Support Assistant, with a shared security posture.
- C4 context and container diagrams in Mermaid, with trust-boundary analysis.
- ADR template with mandatory security, cost and validation sections.
- ADR 0001: provider-agnostic LLM gateway with primary and fallback providers.
- ADR 0002: thin code-first orchestration instead of low-code or a heavy framework.
- ADR 0003: LLM cost control with tenant budgets, model tiering and caching.
- ADR 0004: pooled multi-tenancy with defence-in-depth isolation and a dedicated data plane tier.
- ADR 0005: layered evaluation suite with retrieval metrics, calibrated LLM-as-judge and adversarial security tests.
- Security policy, contributing guide with the change documentation rule, and pull request template.
- CI: markdown lint, em dash guard, link check, secret scan, and a changelog check on pull requests.
- Dependabot updates for SHA-pinned GitHub Actions.

### Fixed

- Markdown tables use the compact separator style required by rule MD060, and the local lint command is pinned to the linter version used in CI.
