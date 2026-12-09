<!-- markdownlint-disable-file MD041 -->
## What

<!-- One or two sentences a non-author understands. -->

## Why

<!-- The problem or decision this serves. Link the ADR or issue. -->

## Type of change

- [ ] New or superseded ADR
- [ ] Correction or clarification of existing content
- [ ] Diagram change
- [ ] CI or repository tooling
- [ ] Other:

## Documentation

- [ ] `CHANGELOG.md` updated under `Unreleased`
- [ ] ADR index and README updated if files were added, renamed or superseded
- [ ] New ADRs list at least three options and fill in every section

## Security impact

<!-- Required. State the impact, or "None, because ...". -->

- [ ] No secrets, tokens or credentials, including in examples
- [ ] No real company, client, employer or personal data; ExampleCo and synthetic data only
- [ ] Any new storage, cache, log or retrieval path keeps tenant isolation (see ADR 0004)
- [ ] New or changed GitHub Actions are pinned to a commit SHA with least-privilege permissions

## Checks

<!-- What you ran, and what you did not verify. -->

- [ ] `npx markdownlint-cli2@0.24.2 "**/*.md"` passes locally
- [ ] Mermaid diagrams render in the GitHub preview
- Not verified:

## How to undo

<!-- For example: revert this PR; or supersede ADR NNNN. -->
