# 21. The CDK diff job skips Dependabot PRs

Date: 2026-12-05
Status: Accepted

## Context
ADR 0016 skips the `CDK diff (demo)` job for fork PRs, because they get no OIDC token. Dependabot (added this week) opens PRs from branches in this repo, so the job's check passed and it ran. It failed every time: `configure-aws-credentials` reported "Could not load credentials from any providers". The run log shows `Secret source: Dependabot`. GitHub gives Dependabot-triggered runs only Dependabot's own secrets and a read-only token, so `AWS_DIFF_ROLE_ARN` was empty and no OIDC token was issued. The failures were not caused by the dependency bumps.

## Options considered
1. **Skip the job when `github.actor` is `dependabot[bot]`.**
2. **Copy `AWS_DIFF_ROLE_ARN` into Dependabot's secrets** and allow OIDC for it. This makes a bot's PRs able to assume an account-wide read role, and ADR 0016 already lists that read as a limitation worth keeping narrow.
3. **Leave the job failing.** Noise on every dependency PR; the check isn't required, but a red cross trains people to ignore it.
4. **Skip on `pull_request.user.login`** instead of the actor. It would keep skipping after a human pushes to the branch, when secrets work again.

## Decision
Option 1. `actor` is the field GitHub uses for the Dependabot limits. A re-run keeps the original actor, so a human re-running the job on a Dependabot PR is skipped too; a human push to the branch changes the actor and the diff runs again.

This adds to ADR 0016's fork-PR skip and leaves its decisions (OIDC roles, the `pull_request` subject, a read-only DiffRole) as they were.

## Consequences
- Dependabot PRs show no diff comment. The reviewer relies on `Lambda build and CDK synth` and the tests; an infrastructure-affecting bump (for example `aws-cdk`) is worth a look at the diff after merge, or by pushing a commit to the branch first.
- The ruleset `protect-main` requires `Lint, types, tests`, `Lambda build and CDK synth` and `Secret scan`, not the diff. A skipped diff job can't block a merge, and the three required checks need no secrets, so they still run on Dependabot PRs.
