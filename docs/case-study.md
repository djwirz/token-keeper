# Token Keeper: case study

How Token Keeper was built, what was proven live, what was left out on purpose, and what went wrong along the way. Every claim links to the PR or ADR it comes from; merged PRs are the project's record.

PR links: [1](https://github.com/djwirz/token-keeper/pull/1) spec · [2](https://github.com/djwirz/token-keeper/pull/2) local foundation · [3](https://github.com/djwirz/token-keeper/pull/3) connect → callback · [4](https://github.com/djwirz/token-keeper/pull/4) sync and refresh · [5](https://github.com/djwirz/token-keeper/pull/5) first deploy · [6](https://github.com/djwirz/token-keeper/pull/6) revocation webhook · [7](https://github.com/djwirz/token-keeper/pull/7) its live proof · [8](https://github.com/djwirz/token-keeper/pull/8) a drift fix · [9](https://github.com/djwirz/token-keeper/pull/9) observability · [10](https://github.com/djwirz/token-keeper/pull/10) its live proof.

## What it is, in one paragraph
A connector service for one provider (GitHub). It runs the OAuth consent, keeps each user's tokens encrypted and alive, syncs a small public snapshot on a schedule, and reports each account's state to a main app through one signed webhook. Its job is to prove that the refresh lifecycle survives concurrency, that tokens stay safe, and that it's deployed and operable. The Instagram angle: Instagram Login's long-lived token and GitHub's user tokens pose the same problem, a credential that lapses at a hard cliff unless renewed, with re-auth as the only way back. Instagram uses one 60-day token you refresh yourself; GitHub splits it into an 8-hour access token and a 6-month refresh token, and adds single-use rotation ([ADR 0002](adr/0002-github-app-with-expiring-user-tokens.md)).

## Timeline
Under four days from spec to a deployed, alarmed system (18 to 22 November), against an appetite of one to two weeks (spec §3):
- **2026-11-18:** spec and ADRs merged (PR 1).
- **2026-11-19 and 20:** three local-only slices. They included real refresh-token rotations against the author's own GitHub account, run through the local runner (PRs 2–4).
- **2026-11-20:**
  - the first deploy, from a laptop after the hand-deployed budget and CI-role stacks; CI deploys through OIDC from then on (PR 5);
  - the revocation webhook, proven live the same day (PRs 6–7).
- **2026-11-21 and 22:** observability, with every alarm forced live (PRs 9–10).
- **Slice 7:** demo polish: the cadence knob and this write-up. The README GIF was never recorded ([why](#why-there-is-no-readme-gif)).

## What was proven live, not just tested
- **IAM narrowing:** `dynamodb:LeadingKeys` and `dynamodb:Attributes` conditions, proven with real calls (`prove_iam.py --live`), not just the policy simulator. The simulator alone can't catch a condition DynamoDB never evaluates ([ADR 0017](adr/0017-dynamodb-condition-keys.md), PR 5).
- **Revocation:** revoke in GitHub's settings, the card flips within seconds, redeliveries are ignored, and a reconnect flips it back ([ADR 0018](adr/0018-revocation-webhook-redeliveries-and-trust.md), "Proven live").
- **Alarms:** all three alarms were fired by their forcing method and recovered, with the emails. A DLQ redrive worked, and real GitHub answered `bad_refresh_token` as expected ([ADR 0019](adr/0019-observability-as-built.md), "Proven live").
- **Rotation:** real refreshes, locally and on `demo`.

## Trade-offs left out on purpose
Each one is written down where it was decided: chosen, not missed.
- **The CDK bootstrap's execution role has `AdministratorAccess`.** A deploy that passes the author's approval can create anything. Narrowing it means re-bootstrapping whenever the stacks use a new service ([ADR 0016](adr/0016-ci-deploys-through-oidc-and-bootstrap-roles.md)).
- **The `due` index partitions by state.** That's a hot partition far beyond demo scale ([ADR 0004](adr/0004-planner-sqs-worker-schedule.md)).
- **The KMS key keeps CDK's default key policy,** so account administrators can still decrypt (spec §9, [ADR 0003](adr/0003-field-level-kms-encryption.md)).
- **Lost rotation.** If GitHub rotates the pair and the response is lost, the account needs re-auth. GitHub documents no grace period (spec §7).
- **Not tested live: does a quiet DLQ stop reporting?** That needs a message left in a DLQ for six hours. It was deferred (ADR 0019, "Still open"; PR 9 review).
- **The dashboard is checked through the API only.** The console needs a passkey, which the browser Claude drives can't complete (ADR 0019).
- **The cadence knob drifts while it's set.** That's accepted for the recording session ([ADR 0020](adr/0020-demo-cadence-knob-in-ssm.md)). The first attempt left it short for about 45 hours (2026-11-23 to 25) after the scripted run was stopped; it cost close to nothing, because the only account had stopped syncing.
- **Nothing notices when revocations stop arriving.** The GitHub App's webhook was found switched off on 2026-11-25 (cause unknown; it last delivered on 2026-11-20). A revoke then flips nothing: the account only reaches `needs_reauth` when its next sync's refresh is rejected, up to about six hours later. No alarm can tell "no revocations" from "no webhook". Found during slice 7, and turned back on.

## How it was built
AI-assisted with Claude Code. The author owned the design, decisions and review, and did everything that needed a human identity: GitHub sign-ins, app settings, AWS account setup, approvals, and revoking.

The workflow that held up:
- **Spec first, then one thin slice per PR,** each slice planned in plan mode and approved before any code.
- **An ADR for every decision that's expensive to reverse,** written as Accepted in the PR that adds it, and never rewritten after merging.
- **A fresh-eyes review of every slice PR** by a separate Claude Code session that only reports. The main session applies the fixes. (Two sessions once fixed the same findings in parallel, PR 5, which is why the review only reports.)
- **Mutation checks:** break the code on purpose and confirm a test fails. They became routine after PR 4, when one exposed a stale-read test with nothing stale in it. Most of the other weak tests below were caught by a real deploy, a real browser or a review.
- **Live drills after each deploy.** Every hand change to AWS waits for the author's go-ahead. Since PR 8, every result is checked against AWS itself, drift included.
- **Mistakes go in the PR description.**

## What went wrong
A selection from PRs 1–10 and the ADRs, grouped by pattern, because the patterns are the story. The PR descriptions have the full lists.

### Tests that claimed more than they checked
The most common mistake, and the reason mutation checks became routine. Only one of these (the stale-read test) was caught by a mutation; the rest by a real deploy, a real browser, a failing CI job or a review.
- **The token-in-logs test (PR 3).** It said it turned every logger to DEBUG, but third-party loggers stayed at WARNING. At DEBUG, botocore would have logged tokens base64-encoded inside KMS request bodies, which the scrubber didn't match. Nothing leaked, because the level is pinned in code. The test was fixed, and the scrubber now matches base64.
- **A stale-read concurrency test with nothing stale in it (PR 4).** The review's mutation (use tokens read before the lease) passed all 25 tests until the test was rewritten.
- **A local runner test that passed while every sync failed** on an unmocked endpoint (PR 4).
- **Tests that checked our own output instead of what the real system reads:**
  - the OIDC subject, so every assume was denied on the first real CI run (PR 5);
  - a synthesizer test that read the template, not the manifest the CLI reads (PR 5);
  - an alarm ARN in the form only the test app writes (PR 9).
- **A "no wildcard IAM" assertion** that missed a wildcard inside an ARN (PR 2).
- **The scripted GIF's "scheduled sync" check passed on a sync nobody scheduled (slice 7).** It only asked whether the snapshot had moved since the connect. On the live run, two connects 3 seconds apart each triggered an immediate sync, and the second one passed as "scheduled", 2 seconds after the connect instead of about 15 minutes. The planner had enqueued nothing. The direct proof was in the logs all along: the planner's enqueue, then the worker's sync, with no callback in between.

### Confident claims about other systems that were wrong
- **"An OAuth App leaves nothing to keep alive."** That had been out of date since GitHub's August 2026 change. ADR 0002 now rests on permissions and the revocation webhook instead (PR 1).
- **An OIDC trust scoped to both a branch and an environment.** GitHub's subject carries no branch when a job uses an environment (PR 1 review).
- **"IAM Identity Center and Organizations are free."** On the free account plan, creating an Organization forces the paid plan. The author caught it before clicking (PR 5).
- **"GitHub documents `action: revoked`."** Only Octokit's schema does (PR 6).
- **"A CI deploy puts back a property changed by hand."** It doesn't. This was only checked after the deploy had run (PR 8).
- **The DLQ redrive.** A review called the destination-less command checked and correct. It fails for a message that never dead-lettered (PR 10).

### Bugs only a real browser or a real deploy showed
- **The receiver's CSP `form-action` blocked the redirect to Token Keeper, then the next hop to GitHub.** Twice, and the first PR description said it "lands on a 404" (PRs 2–3).
- **GitHub's events feed isn't strictly newest first.** The test fakes were generated in order (PR 4).
- **The first real revocation was unsigned,** because the App's webhook secret wasn't saved. The plan's "ping" check had fired before the route existed (PR 7).

### Docs and plans written before the run
- **Runbook timings were optimistic:** the DLQ recovery and PlannerMissing took longer than written (PR 10).
- **A plan wrote `--account-id` for a positional argument** (PR 10).
- **A plan assumed the built-in browser could open the CloudWatch console** (PR 10).
- **An approved plan proved the IAM conditions with the policy simulator alone,** which can't catch a `ForAllValues` condition DynamoDB never evaluates (vacuously true). Caught before running it (PR 5).
- **A residual risk was put at "a few milliseconds";** seconds is the honest estimate (PR 1).

### Bugs the review caught before they shipped
- **A broken client secret raised no alarm.** Rejected client credentials counted as transient, so every refresh would fail and every token expire within eight hours, silently (PR 9 review).
- **`delete_account` could lock a GitHub user out:** a reconnect mid-delete left a GitHub link pointing at a deleted account, and every later connect got `already_linked` (PR 9 review).
- **Every cancelled transaction was treated as a lost lease,** so a throttle dropped the message instead of retrying it (PR 4 review).
- **The deliverer's timing only held for a receiver that fails fast.** A hung receiver would have reached the DLQ in about half an hour, not a day (PR 3 review).

### Design over-reach that was cut
- A circuit breaker and a time-based `needs_reauth` for day-long GitHub outages (PR 1).
- Deploy-first slicing; local-first turned out to suit a project whose proof is mostly Python logic (PR 1).
- A status-only service that would show nothing; this led to snapshot sync, [ADR 0008](adr/0008-sync-snapshots-not-token-vending.md) (PR 1).
- **A scripted README GIF (slice 7).** Modelled on another project's `demo:gif`: Playwright in a signed-in browser profile, checks against the page and DynamoDB after each clip, ffmpeg in Docker, and new local-runner endpoints to rehearse it. About 1,200 lines in all, for a GIF recorded once, with a human at the keyboard throughout anyway (the passcode, GitHub sign-in, the knob, the frame check). Two rehearsals each needed fixes, the live run gave a false pass (above), and the workflow cost more than it saved. It was dropped unmerged, for a hand recording plus one log query.

### Smaller ones worth one line each
- The local runner printed OAuth `code` and `state` in its access log (PR 3).
- A cross-stack export chosen only to silence a synth warning; replaced by SSM, [ADR 0014](adr/0014-stacks-share-urls-through-ssm.md) (PR 3).
- A redelivery guard that remembered only the last delivery ID, which a second revoke and reconnect cycle would have broken (PR 6 review).
- Unsplit fake secrets tripped gitleaks after a push (PR 2).
- Checking too early: two "missing" emails had arrived a minute later (PR 10).
- The planner schedule stayed off for about ten hours in the PlannerMissing drill, not one, because the session paused before re-enabling it (PR 10).
- `aws login` credentials needed `botocore[crt]`, and "it worked" wasn't checked against AWS until the parameters turned out to be missing (PR 5).
- The GIF script waited for Enter in the terminal while the passcode was being typed, without foreseeing that Enter in a password field submits the form, so the first rehearsal's connect went unrecorded and unchecked (slice 7).
- After the scripted run was stopped, its cleanup assessment said the run had stopped before the revoke and blamed the double connect for the dead tokens. The script had in fact revoked on GitHub; the apparent wild refreshing was the loop that only starts after the revoke (slice 7).

## Why there is no README GIF
Spec §11 criterion 1 first asked for a GIF of the live demo. It was never recorded.
- A scripted recording was built, rehearsed twice and cut (see "Design over-reach that was cut"). A hand recording was then planned, and Dan decided not to make one before the project goes live and is archived.
- A design audit then found a bigger problem: the demo page could only show a card changing state. It could not show what the product actually does, which is renewing access in the background, noticing a revocation within seconds, and saying "needs reconnect" instead of failing silently. A GIF of that page would have been a short clip of a status label.
- So the README got a plain-words storyboard SVG and Mermaid diagrams for engineers (PR 15), and the page got a step rail and plain-language banners (PRs 16 and 17). The evidence for the demo is the live-proof sections of ADRs 0018 to 0020. The spec was changed in the same PR that closed the project, so no criterion asks for a GIF.

Where AI went wrong in this part:
- **Tool-first proposals.** Each plan started from a tool (Playwright, ffmpeg, a recorder) and not from what a reader needed to see. It took Dan's pushback and the audit to turn the question around.
- **A wrong claim that the receiver already held event history.** It does not: the status page is lit from the latest event only (PR 16), so it can't replay what happened between events. That is part of why the story lives in the README's storyboard and not on the page.
- **The scripted GIF itself:** a false-pass check and a wrong cleanup assessment, listed above.

## A note on numbers
The repo keeps them as words: "under four days", "about a dollar a month for the KMS key", "within seconds", "about an hour". The precise timings in the ADRs' "Proven live" sections come from single runs.
