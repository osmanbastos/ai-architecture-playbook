# Contributing

Thank you for helping improve this playbook. The single most important rule: **every change is documented**. A reviewer, or you in six months, must be able to tell what changed, why, and what was checked, without reading the diff.

## The documentation rule

Every pull request must include all of the following. CI enforces the changelog; reviewers enforce the rest.

| What | Where | When |
| --- | --- | --- |
| Changelog entry | [CHANGELOG.md](CHANGELOG.md), under `Unreleased` | Every change, no exceptions except the `skip-changelog` label for pure CI maintenance by bots |
| Pull request description | The [PR template](.github/pull_request_template.md), every section filled in | Every pull request |
| Architecture decision record | A new file in [adr/](adr/README.md), from the [template](adr/0000-template.md) | Any change to a decision, a new decision, or a change that contradicts an accepted ADR |
| Updated cross references | README, ADR index, diagrams | Whenever a file is added, renamed or superseded |

"Well documented" means:

- **What** changed, in one or two sentences a non-author understands.
- **Why** it changed: the problem or the decision it serves, with a link.
- **Security impact**: stated explicitly, even when the answer is "none, because ...".
- **What was checked** and **what was not**: never imply a check that did not run.
- **How to undo it**.

## Workflow

1. Never commit directly to `main`. Create a branch: `feat/...`, `fix/...`, `docs/...` or `ci/...`.
2. Keep commits small and use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), for example `docs(adr): add ADR 0006 data retention`.
3. Update `CHANGELOG.md` in the same pull request as the change.
4. Run the local checks:

   ```bash
   npx markdownlint-cli2@0.24.2 "**/*.md"
   ```

   The version is pinned to the one bundled in the CI action, so local and CI results match. When Dependabot updates `markdownlint-cli2-action`, update this version in the same pull request.

5. Open a pull request, fill in the template, and wait for CI to pass and for one review.

## Writing rules

- English only.
- No em dashes anywhere. Use commas, colons or hyphens. CI rejects them.
- Use only the fictional company ExampleCo and synthetic data. Never include real company, client or employer names, real prompts, real schemas or personal data.
- Every ADR lists at least three options and fills in the **Security considerations** section.

## Security rules for contributors

- Never commit secrets, even fake-looking ones. Use placeholders such as `<PROVIDER_API_KEY>`.
- New GitHub Actions must be pinned to a full commit SHA, with the version in a comment.
- Workflows get the minimum `permissions` they need.
- Report vulnerabilities privately, as described in [SECURITY.md](SECURITY.md).
