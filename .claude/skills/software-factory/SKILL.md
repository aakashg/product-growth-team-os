---
name: software-factory
description: Sets up and runs the software factory for a whole product team. Four modes. Set up fills the team's factory config, installs the CodeRabbit constitution and CODEOWNERS in the team's code repo (tailored to its real risky paths), and checks every wire. Intake pulls new customer signals (support, sales calls, in-app feedback, comments, watch drops) into the shared theme registry and drafts tickets. Prioritize is the team's regular job, where bugs go straight to a fix queue, features are ranked by revenue at stake, and items that need a stakeholder get a review list. Watch reads the weekly 3 numbers, Sentry, Arize and funnel data, and routes every drop back into intake. Use on "set up the factory", "software factory", "run intake", "what came in this week", "prioritize the backlog", "rank the themes", "run the watch", "weekly 3 numbers", "what dropped", or "is the factory wired".
---

# Software Factory (team level)

The factory is one loop the whole team runs: **Strategy, Prioritize, Prototype, Code, Watch**, then back to Strategy. This skill runs the parts that belong to the team as a whole. It sets the loop up once, and then it runs the shared jobs on a cadence.

Two loops meet in the middle, and the team's working agreement says who owns which:

- **The PM runs the factory loop.** Intake, prioritization, prototype sign-off and the watch read belong to the PM.
- **Eng owns the coding loop.** Coding agent, PR, CodeRabbit review, human review and merge belong to eng.

Read these before any mode. They live in `product-development/factory/`:

| File | What it holds |
|---|---|
| `factory-config.yaml` | Channels, owners, intake sources, ticket system, cadence, stakeholders, watch list |
| `working-agreement.md` | Who owns each step, and the stakeholder review rule |
| `pm-eng-contract.md` | Which fixes a PM plus agent may draft, and which stay eng-only |
| `themes.yaml` | The shared signal registry. Every signal lands under a theme here |

Paths in this file are relative to `product-development/` unless they start with `.claude/` or name the code repo.

The PM OS has its own factory skill for one PM's projects. This one is for the team: one signals channel, one registry, one ranking, one watch read that everyone sees.

## Pick the mode

| The user says | Mode |
|---|---|
| "set up the factory", "is the factory wired", "install the constitution" | A. Set up |
| "run intake", "what came in this week", "process the signals" | B. Intake |
| "prioritize", "rank the themes", "run the prioritization job" | C. Prioritize |
| "run the watch", "weekly 3 numbers", "what dropped" | D. Watch |

If it's unclear, ask one question. Never run two modes in one pass unless the user asks for the full loop.

## Rules for every mode

1. **Never invent a number, a quote or a customer.** If a source isn't connected or a file doesn't say it, write `NOT CONNECTED` or `NOT IN SOURCE` and move on. A blank beats a made-up figure.
2. **PII rule from `customer-call-summary` applies.** Customer-side people are named by role only. No emails, no phone numbers. Raw exports (support CSVs, in-app feedback dumps) go in `factory/intake/raw/`, which is gitignored. Only the digest is checked in.
3. **Revenue comes from `portfolio.yaml#arr_band`**, never from a guess. Self-serve signals count users, and the ranking says so.
4. **The skill drafts. People decide.** It never creates a Slack channel, clicks an admin setting, merges a PR or changes branch protection. It tells the owner where to click.
5. **Every run writes a dated file**, so the next run can diff against it.

---

## A. Set up

Goal: the team's factory is configured, the code repo has its review gates, and every wire is checked. Run it once per team, then again whenever the roster or the code repo changes.

### A1. Fill the config

1. Read the root `CLAUDE.md` for the team roster and Slack channels. If it's still the unfilled template, ask for everything below in one message instead.
2. Open `product-development/factory/factory-config.yaml`. Fill every `[bracket]` you can from the roster. Ask the user for the rest in one message, listed. The fields that matter most:
   - `signals_channel`: one channel where every signal lands. One. Not one per source.
   - `alerts.channel` and `alerts.owner`: where Sentry posts, and the one named person who reads it.
   - `tickets.system`: `linear` or `airtable`, plus the team or base.
   - `stakeholders`: who signs off on what (pricing, legal, a partner team).
   - `watch.features`: each feature on the weekly read, with its 3 numbers.
3. Leave any field the user can't answer as `[bracket]` and list it under "Still open" in the setup note.
4. Put the team, PM, eng lead and designer names into the header lines of `factory/working-agreement.md` and `factory/pm-eng-contract.md`. Leave the "Agreed on" date and the signature lines blank. Those are for the PM and eng lead to fill when they sign.

### A2. Check what's connected

Run `claude mcp list`. It shows this machine's connectors, which may differ from a teammate's. Match names loosely: "claude.ai Slack" counts as `slack`. For each tool in the config, mark it connected or not:

| Tool | MCP to look for | Needed for |
|---|---|---|
| Slack | `slack` | Intake from the signals channel, posting the ranking |
| Linear or Airtable | `linear`, `airtable` | Creating tickets |
| Sentry | `sentry` | Watch, triage |
| PostHog or Amplitude | `posthog`, `amplitude` | The 3 numbers, funnels |
| Arize | `arize` | Eval pass rate |

If one is missing, point to the vendor's own MCP setup page and give the add command it documents (for Sentry: `claude mcp add --transport http sentry https://mcp.sentry.dev/mcp`). Don't guess a command for a vendor you haven't checked. Every mode still runs without it. The missing source shows as `NOT CONNECTED`.

### A3. Install the code-step gates in the product's code repo

The Team OS holds knowledge. The gates belong in the repo where the product's code lives. Ask for its path if `factory-config.yaml#code_repo.path` is empty.

If the code repo already has a `.coderabbit.yaml` generated by the Company OS (`make guardrails`), the company file wins. Don't overwrite it. Add the team's extra risky paths to the company config's `code.team_extra_paths` and say so in the setup note.

1. **Map the real risky paths first.** List the code repo's directories and find every one that touches auth, money, schema, infra, secrets or personal data. Skip `node_modules`, `dist` and `build`. Search by name, then by content, because names miss a lot:
   - **Auth**: `auth`, `login`, `session`, `jwt`, `guards`, `users`
   - **Money**: `billing`, `payment`, `stripe`, `checkout`, `invoice`, and any file importing a payment SDK or handling its webhooks
   - **Schema**: `migrations`, `prisma/schema.prisma`, ORM models and schemas (`*.schema.ts`, `models/`, `alembic/`)
   - **Personal data**: forms that collect names or emails, user profiles, anything that sends user IDs to analytics or ad platforms, outbound email
   - **AI**: prompt files, tool or function definitions, token budgets
   - **Endpoints guarded by a shared secret**, webhooks, URL fetchers and image proxies (SSRF risk)
   - **Bootstrap and infra**: `main.ts` or app entry (CORS, middleware), `Dockerfile`, deploy config (`cloudbuild.yaml`, `vercel.json`, `fly.toml`), `infra/`, `*.tf`, `scripts/` that write to production data
   - **Secrets**: `secrets/`, `.env*`, env schema files

   Run `git ls-files | grep -E '(^|/)\.env($|\.)' | grep -v example`. **If a real `.env` is tracked in git, stop and tell the user before anything else.** Keys in git history need rotating, and removing the file doesn't undo that.
2. **Copy the two templates** from `.claude/skills/software-factory/templates/` into the code repo, on a new branch named `factory-gates`. If the repo has uncommitted changes, stop and ask first:
   - `coderabbit.yaml` becomes `.coderabbit.yaml` at the repo root.
   - `CODEOWNERS` becomes `.github/CODEOWNERS`.
3. **Tailor them.** Replace the generic risky globs with the paths you found in step 1. Keep the generic ones too, so a new `billing/` folder next year is still caught. Replace `@your-org/...` with the owners from `factory-config.yaml#code_repo.owners`: `platform` takes infra and the guardrail files, `security` takes auth, secrets and personal data, `payments` takes money, `data` takes schema and migrations. Keep the guardrail lines (`/.claude/`, `/CLAUDE.md`) even if those files don't exist yet, so they're owned the day an agent adds them. Point `knowledge_base.code_guidelines` at the repo's own `CLAUDE.md` and rules files.
4. **Add the PM column.** Replace the `REPLACE-WITH-PM-DRAFTABLE-GLOBS` line in the constitution's "PM-drafted PR stays in the PM column" check with the globs in `factory-config.yaml#code_repo.pm_draftable`. **Eng-only always wins.** If a PM glob sits inside an eng-only path (`scripts/data/**` under `scripts/**`), drop it from the PM list and say why. If the list is empty, leave the check in warning mode and say so.
5. **Validate.**
   - `grep -rn REPLACE-WITH- .coderabbit.yaml .github/CODEOWNERS` returns nothing.
   - The YAML parses (`python3 -c "import yaml,sys; yaml.safe_load(open(sys.argv[1]))" .coderabbit.yaml`). If you have network access, download `https://coderabbit.ai/integrations/schema.v2.json` and validate with Python's `jsonschema` (`Draft7Validator(schema).iter_errors(config)` should return nothing). Otherwise mark it NOT CHECKED.
   - For each CODEOWNERS line, count matches with `git ls-files ':(glob)<pattern>'` (add `**` for folder lines). Each must match a real file or be a deliberate catch-all for future folders. Say which. Once the branch is on GitHub, `gh api repos/{owner}/{repo}/codeowners/errors` gives GitHub's own check.
6. **Don't push.** Commit on `factory-gates` and paste `git show --stat` into the setup note. Eng reviews it like any other PR, since these files decide what merges alone.

### A4. The setup check

Report each line as PASS, FAIL or NOT CHECKED. Never write PASS for something you didn't see.

1. Config has no `[bracket]` left in the required fields (`signals_channel`, `alerts.channel`, `alerts.owner`, `tickets.system`, at least one `watch.features` entry).
2. `working-agreement.md` and `pm-eng-contract.md` have names filled in (A1 step 4). Signed and dated counts as PASS. Names without signatures is "waiting on signatures", not FAIL.
3. `.coderabbit.yaml` parses and names every risky path you found in A3.
4. `.github/CODEOWNERS` covers the same risky paths.
5. Branch protection on `main` requires Code Owner review and the CodeRabbit status. You can only see this with `gh api repos/{owner}/{repo}/branches/main/protection`, using `code_repo.github` for owner and repo. If you can't read it, NOT CHECKED, and tell eng where to click.
6. Sentry alerts post to `alerts.channel` with the two starter rules (new issue, regression). NOT CHECKED unless the Sentry MCP shows the rules.
7. Each `watch.features` entry has a metric file in `product-development/analytics/metrics/{area}/` for its 3 numbers. On a new team this usually fails. List each missing definition as a gap for the analyst.

End with a short setup note: what changed (one line per file), the check table, "Still open" (each item with the person who owns it), and the next step: "Run intake."

---

## B. Intake

Goal: every new signal from the last cycle lands in `themes.yaml` under a theme, with its source, and the new themes have ticket drafts.

### B1. Gather the signals since the last run

Find the last file in `factory/intake/`. Everything after its date is new. Read each source the config lists:

| Source | Where it comes from |
|---|---|
| Sales and CS calls | `product/customers/accounts/*/calls/summaries/` newer than the last run |
| Support | `factory/intake/raw/support-*.csv` or the support tool's MCP |
| In-app feedback | `factory/intake/raw/feedback-*.csv`, or the analytics tool's survey export |
| Comments and social | Messages in `signals_channel` (Slack MCP), or `factory/intake/raw/social-*.md` |
| Design audits, investigations | `design/audits/`, `analytics/investigations/`, `engineering/bug-investigations/` newer than the last run |
| Watch drops | `factory/watch/weekly/` files newer than the last run, section "Routed to intake" |

If a source has nothing new, say "nothing new". If it isn't connected, say `NOT CONNECTED`.

### B2. File each signal under a theme

For each signal:

1. **Type it.** `bug` (something is broken), `ux` (works, but people stumble), `feature` (something missing), `question` (confusion, docs gap).
2. **Match it to a theme** in `themes.yaml`. Match on the problem the customer has, in their words. If none fits, create a new theme with a short slug and a one-line problem statement.
3. **Attach the evidence.** Source file or link, date, account slug (if a named account), and at most one quote. Quotes are role-attributed and copied exactly. Never paraphrase inside quote marks.
4. **Link the feature** if one exists in `feature-index.yaml`.

Then update each touched theme's rollup: `signal_count`, `accounts` (slugs), `first_seen`, `last_seen`.

### B3. Draft tickets

For each new theme, and each theme whose `signal_count` crossed the config's `intake.ticket_threshold`, draft one ticket. Skip themes that already have a `ticket` (add the new evidence to it instead) and themes in `watching`:

```
Title: <the customer's problem, in their words>
Theme: themes.yaml#<slug>
Type: bug | ux | feature | question
Evidence: <N signals from M accounts, sources listed>
Accounts: <slugs, with arr_band>
Metric it should move: <from the theme, or "PM to set">
```

If the Linear or Airtable MCP is connected and the user said to create tickets, create them and write the ticket ID back into `themes.yaml`. Otherwise keep them as drafts in the digest.

### B4. Write the digest

Save `factory/intake/{YYYY-MM-DD}-intake.md`:

```
# Intake, {date}
Window: {last run date} to {today}
Sources: <one line each: N new, nothing new, or NOT CONNECTED>

## New themes
<slug: one-line problem, N signals, accounts>

## Themes that grew
<slug: +N signals, new accounts>

## Ticket drafts
<the B3 blocks>

## Signals filed
| Date | Source | Type | Theme | Account | Evidence |
```

Post a 5-line version to `signals_channel` if Slack is connected and the user says to.

---

## C. Prioritize

Goal: one ranked list the team builds from. Run it on the cadence in `factory-config.yaml#prioritize.cadence` (weekly is the default), after intake.

### C1. Split bugs from everything else

Bugs don't wait for a ranking. For each `bug` theme:

1. Read `pm-eng-contract.md`. Does the fix sit in the PM column (copy, empty states, UI edge cases, logging) or the eng-only column (auth, billing, migrations, infra, security)?
2. PM column goes to the **fix queue**: a PM with a coding agent can draft the PR, and eng reviews it.
3. Eng-only goes to an **eng ticket** with the evidence attached.
4. Severity comes from the evidence. Money or data wrong for any customer is urgent. Many users blocked is urgent. One user with a workaround is normal.

### C2. Rank the rest by revenue at stake

For every `feature`, `ux` and `question` theme:

1. **Revenue at stake** = the sum of the `arr_band` midpoints of the named accounts behind it, read from `portfolio.yaml`. Show the bands, then the sum. Example: `100k-250k` counts as 175K.
2. **Renewal pressure**: flag any account behind the theme with a `renewal_date` or `next_milestone` in the next 90 days.
3. **Self-serve weight**: signals with no named account count as users. Report them next to revenue. Never convert them to dollars without a source for the price.
4. Sort by revenue at stake. Break ties with renewal pressure, then signal count, then unnamed accounts and self-serve users. Leave out themes in `watching` or `shipped`.
5. If one account carries most of the ranking, check its `portfolio.yaml` entry is current (renewal date not passed, `last_updated` recent). Flag it if not.

Ticket counts alone mislead. A theme with 34 signals from three big accounts can outrank one with 2,000 from free users. Say that in the output when it happens.

### C3. Mark what needs a stakeholder

Read `factory-config.yaml#stakeholders`. An item needs review if it matches any trigger there (pricing or packaging, a legal or privacy question, a promise to a named customer, work owned by a partner team) or if it touches an eng-only path.

For each one, write the ask in one sentence, the person, and the due date (the config's `review_window_days` from today).

### C4. Draw the cut line

The team builds from the top. `factory-config.yaml#prioritize.slots` says how many items fit in the next cycle. Everything above the line goes to Prototype or straight to a ticket for build. Everything below waits for the next run.

One exception: a copy-only change in the PM column of the contract can be drafted by a PM with a coding agent without taking a slot. Say so next to it.

For each item above the line, name its contract column (PM, eng-only, or split) so Step 3 starts with the right people in the room.

### C5. Write the ranking

Save `factory/prioritization/{YYYY-MM-DD}-ranking.md`:

```
# Prioritization, {date}
Input: intake/{date}-intake.md, themes.yaml at commit {sha}

## Fix queue (bugs, no ranking)
| Theme | Severity | Contract column | Next step | Owner |

## Ranked themes
| # | Theme | Revenue at stake | Accounts (bands) | Renewal in 90 days | Self-serve users | Signals |
--- cut line: {slots} slots ---

## Needs stakeholder review
| Theme | Ask | Who | Due |

## What changed since last run
<moves up or down, and why>
```

If a stakeholder's answer changes the order, log it with `/decision-log-entry`. The order is the strategy, so changes to it get a record.

---

## D. Watch

Goal: the team sees, once a week, whether what shipped is working, and every drop goes back into intake. Run it on `factory-config.yaml#watch.cadence` (Monday is the default).

### D1. Read the 3 numbers for each watched feature

For each entry in `watch.features`, read the metric definitions from `analytics/metrics/{area}/` and pull this week and last week:

1. **Usage**: the feature's active users or uses.
2. **Retention**: the share of last period's users who came back.
3. **Quality**: thumbs-down rate for AI features. For non-AI features, the quality number the config names (error rate on the flow, support tickets per 1,000 users).

Pull from PostHog or Amplitude through the MCP, or run the canonical query in `analytics/queries/{area}/`. If neither works, write `NOT CONNECTED` for that number. If no metric file defines it, write `NOT DEFINED` and list it under "Setup gaps" for the analyst. Never fill a number from memory or an old report.

### D2. Read operations and evals

- **Sentry**: new issues and regressions in the last 7 days on the watched flows, with user counts. Count what's open without an owner.
- **Arize**: eval pass rate for each AI feature, this week against last. Note any eval that went from pass to fail.
- **Funnels**: each watched funnel in `watch.funnels`, step by step. Name the step with the biggest drop.
- **BI** (optional): only if the config names a dashboard and an export is in `factory/intake/raw/`.

Run both Sentry and Arize on AI features. A timeout fires in Sentry. A wrong answer with no crash only shows in an eval.

### D2b. Check the fixes still being watched

For each theme in `themes.yaml` with `status: watching`, check the fix held: no new events on its Sentry issue since the fix's release, or the metric it was meant to move holding where the fix left it. Write VERIFIED, NOT VERIFIED or NOT VERIFIED YET, with what you checked. When a theme is VERIFIED two reads in a row, set it to `closed`.

### D3. Call the drops

A number is a **drop** when it moves past the threshold in `watch.thresholds`, against last week. Default thresholds: usage down 10%, retention down 5 points, thumbs-down up 5 points, any eval down 5 points, any new Sentry issue on a money or sign-in flow.

For each drop, write one line: what moved, by how much, where it shows (funnel step, Sentry issue, eval), and the likely cause, marked "likely" unless a source proves it.

### D4. Route drops back to intake

Every drop becomes a signal. Append it under "Routed to intake" in the weekly file, with type `bug` (Sentry, eval failures) or `ux` (funnel and usage drops), and the theme it most likely belongs to. The next intake run files it in `themes.yaml`. Nothing waits for someone to remember.

Unowned Sentry issues on watched flows go to `alerts.owner` by name in the weekly file.

### D5. Write the weekly read

Save `factory/watch/weekly/{YYYY-MM-DD}.md`:

```
# Watch, week of {date}
Sources: <PostHog/Amplitude, Sentry, Arize, BI: connected or NOT CONNECTED>

## The 3 numbers
| Feature | Usage | Retention | Quality | vs last week |

## Operations (Sentry)
<new issues, regressions, unowned count, owner named>

## Evals (Arize)
<pass rate per AI feature, any pass-to-fail>

## Funnels
<biggest drop step per funnel>

## Fixes still being watched
| Theme | Shipped | Check | Result |

## Drops
<one line each, or "None called" with the reason. No numbers is not a clean bill of health>

## Routed to intake
| Signal | Type | Likely theme | Evidence |

## Setup gaps for the owners
| Gap | Owner |
```

If Slack is connected and the user says to, post the 3-numbers table and the drops to `signals_channel`. `/weekly-synthesis` picks the file up on Friday.

---

## When the factory stalls

- **Intake is empty two runs in a row.** A source broke, or nobody is posting to the signals channel. Check the source table in the last digest.
- **The ranking never changes.** Stakeholder reviews are sitting. Look at "Needs stakeholder review" and chase the oldest.
- **The fix queue grows.** PMs aren't drafting PM-column fixes, or eng isn't reviewing them. Raise it in the next retro with the queue length.
- **Watch shows NOT CONNECTED every week.** Fix the MCP. A watch read without numbers is a calendar reminder.
