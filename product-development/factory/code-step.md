# Step 4 - Code: the team's review gates

Eng owns this step. The PM's part is to know where the gates are and to draft PM-column fixes that pass them.

The loop: a coding agent drafts the change, opens a PR, CodeRabbit (or a Claude reviewer) reads it against the team's constitution, a human approves, and it merges to `main`. Low-risk PRs can merge once CodeRabbit approves them and a human signs off. High-risk PRs always wait for a named code owner.

Everything here lives in the **product's code repo**, not in this Team OS. The templates are in `.claude/skills/software-factory/templates/`, and `/software-factory` set up copies them over and tailors them.

**If your company runs the Company OS, the company file wins.** Its guardrail render (`make guardrails`) writes `.coderabbit.yaml` and a marked block in `.github/CODEOWNERS` into this repo, and overwrites the team template. Put team-specific risky paths in the company config's `code.team_extra_paths` instead of editing the generated file.

## The three files that decide what merges

| File | Where | What it decides |
|---|---|---|
| `.coderabbit.yaml` | Code repo root | How strict the reviewer is, which paths it may approve, which checks block |
| `.github/CODEOWNERS` | Code repo | Which named humans must approve which paths |
| Branch protection on `main` | GitHub settings | Turns both of the above into rules nobody can skip |

They only work together. CodeRabbit can withhold approval, but it can't make a specific person review. CODEOWNERS names the person, but only blocks the merge once branch protection says so.

## The constitution

TinyFish's Shuhao Zhang had CodeRabbit read every PR against a constitution written by the team's head of engineering. Low-risk PRs merged on their own and high-risk ones went to an engineer. The team template is based on the one in [ship-to-production-kit](https://github.com/aakashg/ship-to-production-kit/blob/main/.coderabbit.yaml). It has two halves:

- **Conventions.** The reviewer reads the same `CLAUDE.md` and `.claude/rules/` files the coding agent reads, so the two argue from the same page. Path instructions add the rules per folder.
- **Strictness.** The `chill` profile, auto-approval capped at low merge risk, and an override list of paths CodeRabbit may never approve.

What the team version adds:

1. **The PM column check.** A PR marked "PM-drafted" (or on a `pm/` branch) may only touch the globs in `factory-config.yaml#code_repo.pm_draftable`. Those globs are the left column of `pm-eng-contract.md` in file form. Anything outside them gets flagged.
2. **The Sentry rule.** Removing a `captureException` or `logger.error` without a replacement blocks the PR. An expected case gets a lower level and a tag, so the team can still count it.
3. **The factory link.** Every fix links its ticket, and its Sentry issue if it has one, so the watch read can check the fix held.

Who writes it: the eng lead. The PM reads it and can propose changes to the PM column, through a PR that a code owner approves.

## CODEOWNERS for high-risk paths

Put a named owner on every path where a bad merge costs money, leaks data or takes the product down:

| Area | Typical paths | Owner |
|---|---|---|
| Auth and sessions | `**/auth/`, `**/authn/`, `**/authz/`, session middleware | Security |
| Money | `**/billing/`, `**/payments/`, and any module named after a payment vendor | Payments |
| Schema | `**/migrations/`, ORM schema files | Data |
| Infra | `infra/`, `*.tf`, `Dockerfile`, deploy config | Platform |
| Secrets | `**/secrets/`, `.env*` | Security |
| The guardrails themselves | `.github/`, `.claude/`, `CLAUDE.md`, `.coderabbit.yaml` | Platform |

Five things that catch teams out:

1. **Vendor-named folders slip through.** A payments module called `stripe/` or `checkout/` matches none of the generic globs. Set up searches by content as well as name for this reason. Add one line per real folder.
2. **Last match wins.** Put the catch-alls first and the specific lines after.
3. **Owners need write access.** A GitHub team without write access to the repo is silently ignored.
4. **Use teams, not people.** One person on vacation shouldn't block a hotfix.
5. **The guardrail files need owners too.** If `.coderabbit.yaml` has no owner, an agent PR can weaken the constitution and get approved by the constitution it weakened.

## Branch protection (eng or an admin clicks this)

GitHub, Settings, Branches, rule for `main`:

- Require a pull request before merging, with at least 1 approval
- Require review from Code Owners
- Require status checks: `CodeRabbit` plus your CI tests
- Don't allow bypassing the above settings

## How a PM-drafted fix moves through

1. `/software-factory prioritize` puts a bug in the fix queue, in the PM column.
2. The PM gives the coding agent the behavior in one sentence, on a `pm/` branch.
3. The agent shows the diff first, adds a test, keeps the Sentry report, and opens the PR marked "PM-drafted" with the ticket and Sentry links.
4. CodeRabbit reviews. The PM-column check passes only if every file is in the PM column.
5. An engineer reviews and merges. The PM never merges and never deploys.
6. The next Monday's watch read checks the issue stayed resolved.
