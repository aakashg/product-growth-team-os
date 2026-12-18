# PM and Eng operating contract: Sentry and coding agents

> Part of the team's software factory. The working agreement (`working-agreement.md`) says who owns each step. This page says which code a PM plus agent may touch. The same split is enforced in the code repo by `.github/CODEOWNERS` and the PM-column check in `.coderabbit.yaml`, so keep all three in sync when you change a row.

Team: ________  PM: ________  Eng lead: ________  Agreed on: ________

## Why we're doing this

Sentry tells us when users hit a broken flow. Coding agents can draft the fix. This page says who does what, so the PM can move fast on product fixes and eng keeps control of the risky parts.

Every agent PR gets a human review before it merges. No exceptions.

## Who may draft a PR

| PM + agent may draft the PR | Eng-only |
|---|---|
| User-facing copy and error messages | Auth, sign-in, sessions, permissions |
| Empty, sold-out, loading and zero states | Billing, payments, pricing logic, refunds |
| UI edge cases (stale page, double click, retry loops) | Data migrations and schema changes |
| Logging, Sentry tags, breadcrumbs, warning levels | Infra, deploy config, middleware, CORS |
| Small display bugs with a clear repro | Security settings, secrets, PII handling, sample rates |

If a fix needs both columns, the PM drafts the PM half and files a ticket for the rest, with the Sentry link and trace attached.

Our additions or changes to this table: ________

The PM column as file globs, for CodeRabbit: `factory-config.yaml#code_repo.pm_draftable`.

## How a PM fix ships

1. The PM states the behavior in one sentence. Example: "When a code is sold out, the card says Out of stock."
2. The agent shows the root cause and the diff before it edits anything.
3. The PR keeps the Sentry report. Expected cases get a lower level and a tag. Nobody deletes the line that sends the alert.
4. The PR includes tests, and the full suite passes.
5. The PR bumps the release.
6. Eng reviews and merges. The PM never pushes to main and never deploys.
7. After deploy, the PM checks the issue is resolved in the new release with no regression, and posts the note on the ticket.

## Review checklist (both of us use it)

1. Does the diff change what the user sees, or only what the logs say?
2. Is the Sentry report still there?
3. Does it handle the race, where the page went stale before the click?
4. Would we be fine with this exact screen going to every user tomorrow?

## Alerts

- Channel: #________ (a dedicated one the PM reads, same as `factory-config.yaml#alerts.channel`)
- Rules: a new issue is created, and an issue regresses.
- Scope: user-facing flows only. Ours are: ________
- Owner of each alert: ________
- Eng or an admin sets up the Slack integration.

## Sampling and privacy (eng owns these)

- Eng sets every sample rate: traces, session replay and replay on error. The PM can ask for more on a launch week.
- Replays keep text masked, the Sentry default. Unmasking needs eng sign-off and never covers passwords, payment fields or personal data.
- User tags use an ID. Email or IP only if eng and legal say yes.
- Nobody pastes secrets or customer data into a prompt, ticket or PR.

## When we revisit this

After the first ________ PM-drafted PRs, or in ________ weeks, whichever comes first.

Signed: PM ________  Eng lead ________
