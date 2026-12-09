# Security policy

Security is a first-class concern in this playbook, not an appendix. Every ADR has a mandatory security section, and the reference architecture shows trust boundaries explicitly.

## Scope

This repository contains documentation only: Markdown, Mermaid diagrams and CI configuration. There is no runtime code, no deployed service and no data store.

Relevant concerns for this repository are:

- Accidental commit of secrets (API keys, tokens, credentials).
- Accidental inclusion of real personal data or proprietary material.
- Supply-chain risk in the CI workflow (third-party GitHub Actions).
- Guidance in the ADRs that would lead readers to an insecure design.

## Controls in place

| Risk | Control |
| --- | --- |
| Secrets in commits | `.gitignore` blocks `.env` and key files; gitleaks scans the full history on every push and pull request |
| Third-party Actions tampering | Every Action is pinned to a full commit SHA, not a mutable tag; Dependabot proposes updates |
| Excessive CI privileges | Workflow runs with `permissions: contents: read` only |
| Real or proprietary data | All examples use the fictional company ExampleCo and synthetic data only |
| Insecure guidance | Each ADR documents threats, mitigations and residual risk in a dedicated section |

## Reporting a vulnerability

If you find a security issue, for example a committed secret or guidance that could lead to an insecure implementation, please do not open a public issue. Use GitHub's private vulnerability reporting on this repository (Security tab, "Report a vulnerability").

You can expect an acknowledgement within 5 business days.
