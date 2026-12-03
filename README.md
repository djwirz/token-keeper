# Token Keeper

Connecting an app to your account is the easy part. Keeping that connection alive is the hard part. Access quietly runs out, and the app carries on showing old data as if nothing were wrong.

Token Keeper does the keeping. It renews access before it runs out, notices within seconds when you pull the plug, and when it can't keep a connection alive it says so ("needs reconnect") instead of failing silently.

![Four panels. 1: you connect an app and it is handed a key. 2: the key expires every 8 hours and Token Keeper swaps it for a fresh one before it runs out. 3: if you pull the plug, Token Keeper notices within seconds. 4: it tells the app "needs reconnect" instead of leaving stale data. A strip below shows what happens without it: stale data forever.](docs/media/story.svg)

**Status:** v1 is done: built, deployed and proven live (evidence: [revocation](docs/adr/0018-revocation-webhook-redeliveries-and-trust.md#proven-live-2026-11-20), [alarms](docs/adr/0019-observability-as-built.md#proven-live-2026-11-21-and-22), and the [case study](docs/case-study.md)). There is no demo GIF yet; one could still be added ([docs/deploy.md](docs/deploy.md), "Recording the README GIF"). Design: [docs/spec.md](docs/spec.md) and [docs/adr/](docs/adr/). How it was built: [docs/case-study.md](docs/case-study.md).

<!-- PLACEHOLDER (optional; only if a GIF is recorded later): the demo GIF, then the "What happened underneath" table
     (time, what was done, the real log line or event). The demo page's steps are named
     "Connected", "Kept in sync" and "Access revoked"; use exactly these words in the table. -->

## How it works (for engineers)

Token Keeper is a connector service: it holds OAuth tokens, refreshes or re-verifies them on a schedule, and reports each account's state to a main app through one signed endpoint. First provider: GitHub. The main app never holds a token; it only receives signed events. The full design is in [docs/spec.md](docs/spec.md) and the decisions behind it are in [docs/adr/](docs/adr/).

```mermaid
flowchart TB
    GH["GitHub<br/>issues and renews tokens"]
    TK["Token Keeper<br/>stores tokens encrypted, renews and checks on a schedule"]
    WH["Signed webhook<br/>one event per state change"]
    APP["Main app (the demo receiver)<br/>never sees a token"]
    GH <-->|"tokens, profile, revocation webhook"| TK
    TK --> WH --> APP
```

Each account is in one of two states. It stays `active` through temporary errors, and goes to `needs_reauth` only when GitHub says the grant is gone; the tokens are then deleted and the user reconnects ([spec §7](docs/spec.md), [ADR 0011](docs/adr/0011-account-identity-and-contract-states.md)).

```mermaid
stateDiagram-v2
    [*] --> active: connect ok
    active --> active: temporary error, back off and retry
    active --> needs_reauth: revoked, refresh rejected or expired, 401 after refresh
    needs_reauth --> active: user reconnects
```

Why the renewal is done carefully: each GitHub refresh token works only once, so two renewals at the same moment would lose the account. The worker renews only while holding a lease ([ADR 0002](docs/adr/0002-github-app-with-expiring-user-tokens.md), [ADR 0015](docs/adr/0015-sync-worker-failures-and-lease-budget.md)). Events carry the full state, so a late or repeated one is harmless ([ADR 0005](docs/adr/0005-standard-webhooks-full-state-events.md), [ADR 0012](docs/adr/0012-receiver-dedupes-on-version.md)).

## Why GitHub

Instagram Login's long-lived token and a GitHub App's user tokens pose the same problem: a credential that lapses at a hard cliff unless it's renewed in time, and re-auth as the only way back. Instagram uses one 60-day token that you refresh yourself; GitHub splits it into an 8-hour access token and a 6-month refresh token. A connector for either has to track expiry, renew well before the cliff, tell a passing error from a user who's gone, and tell the product. GitHub adds one twist: each refresh token works only once, so two concurrent refreshes would lose the account, and the worker refreshes only under a lease. The comparison and the alternatives are in [ADR 0002](docs/adr/0002-github-app-with-expiring-user-tokens.md).

## Run it locally

Needs [uv](https://docs.astral.sh/uv/) (it fetches Python 3.12 itself). No AWS account or Docker: AWS calls (DynamoDB, SQS, KMS) go to an in-process [moto](https://github.com/getmoto/moto) server. GitHub is the real one.

**One-time: a GitHub App** (spec §5). At GitHub → Settings → Developer settings → GitHub Apps → New:
- Callback URL `http://localhost:8001/callback`; **Expire user authorization tokens** on; no permissions; webhook **Active** off for now.
- Generate a client secret, then add it and the **Client ID** (it starts with `Iv`; the numeric App ID won't work) to `.env.local` (gitignored, created on first run):

```
GITHUB_CLIENT_ID=...
GITHUB_CLIENT_SECRET=...
```

Then:

```bash
uv sync
uv run python -m local.run
```

Open http://localhost:8000, enter the demo passcode (in `.env.local`) and approve the app on GitHub. You come back to the status page with `?result=connected`, and your profile appears once the deliverer has posted `account.connected` (a second or so). The callback also enqueues an immediate sync, so your recent public activity follows a moment later. The runner runs the planner every 30 seconds in place of the 15-minute schedule. Accounts sync about every six hours; to watch scheduled syncs locally, add `SYNC_INTERVAL_MINUTES=15` to `.env.local` (15 to 360, [ADR 0020](docs/adr/0020-demo-cadence-knob-in-ssm.md)). To force a real refresh-token rotation without waiting 8 hours, `curl -X POST http://127.0.0.1:8002/expire`: it marks access tokens as expired and runs the planner, so the next sync refreshes against GitHub. Token Keeper runs on :8001; without the GitHub App values only the receiver starts. Data lives in memory and is gone when the runner stops.

To send signed synthetic events straight to the receiver instead:

```bash
uv run python -m local.send_event --version 1
uv run python -m local.send_event --version 2 --state needs_reauth --reason revoked
```

## Checks

```bash
uv run ruff check . && uv run ruff format --check . && uv run mypy && uv run pytest
```

CDK synth (needs Node 22+; `Budget` is only synthesized when `BUDGET_EMAIL` is set):

```bash
npm ci
scripts/build_lambda.sh
BUDGET_EMAIL=you@example.com npx cdk synth
```

## Deploy

One environment, `demo`. PRs get a `cdk diff` comment through a read-only OIDC role, and merges to `main` deploy `DemoReceiver` and `TokenKeeper` after approval in the GitHub `demo` environment. `Budget` and `CiRoles` are deployed by hand. First-deploy order, CI setup and operator steps: [docs/deploy.md](docs/deploy.md).

## Layout

| Path | What |
|---|---|
| `src/token_keeper/contract/` | The contract a main app uses: webhook signing, connect links, event schema |
| `src/token_keeper/handlers/` | Token Keeper's Lambdas: `connect`, `callback`, `planner`, `worker`, `deliverer` |
| `src/token_keeper/` | Store (DynamoDB), KMS, GitHub client, token-scrubbing logger |
| `receiver/` | The demo receiver (the stand-in main app) |
| `local/` | Local runner and synthetic event sender |
| `infra/` | CDK app: `Budget`, `CiRoles`, `DemoReceiver` and `TokenKeeper` stacks |
| `scripts/` | Lambda build, demo secrets, IAM proof |
| `tests/vectors/` | Test vectors from independent sources |
