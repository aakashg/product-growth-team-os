# Step 5 - Watch: the team's shared setup

The PM owns the weekly read. The alerts owner owns the alerts channel. Both read from the same tools, set up once for the team.

A fix counts as done once the watch read shows it held for users. Merging is the halfway point.

## What each tool watches

| Tool | Watches | Catches | Misses |
|---|---|---|---|
| Sentry | Errors, slow requests, session replays | A user hit a broken flow | A wrong answer that didn't crash |
| Arize | Evals and traces on AI features | A bad AI answer with no error | Anything outside the AI step |
| PostHog or Amplitude | Funnels, usage, retention | Where people drop off | Why the step failed |
| BI (Tableau, Power BI) | Revenue and business metrics | Slow trends across quarters | Anything this week |

When a complaint starts with "a user couldn't," it goes to Sentry first. For AI features, run Sentry and Arize together. A timeout fires in Sentry. A wrong answer with no crash only shows in an eval.

## 1. Sentry alerts: one channel, one named owner

Set in `factory-config.yaml#alerts`.

- **One channel**, like `#[team]-alerts`. Only Sentry posts there. An alert in a busy eng channel scrolls away.
- **Two starter rules.** A new issue is created on a watched flow. An issue regresses after it was resolved.
- **Scope it to user-facing flows** that make money or keep users: sign-in, checkout, upgrade, invite, onboarding. Admin noise goes elsewhere.
- **One named owner.** A person, written in the config. They triage the channel every working day and hand each issue to the PM column or to eng per `pm-eng-contract.md`.
- **Eng owns the sample rates and privacy settings.** Replays keep text masked. User tags use an ID, never an email.

The Slack integration needs an admin click in Sentry and in Slack. `/software-factory` set up says where. It never clicks it.

## 2. The weekly 3 numbers

Sumit Chauhan, EVP of Microsoft Office, [keeps it to three numbers](https://www.news.aakashg.com/p/excel-agent-ship-decision) in one weekly report. The team does the same for every watched feature:

| Number | Question it answers | Where it's defined |
|---|---|---|
| Usage | Are people using it? | `analytics/metrics/{area}/` |
| Retention | Do they come back? | `analytics/metrics/{area}/` |
| Thumbs-down (AI features) | Is it any good? | Feedback event in PostHog or Amplitude |

Non-AI features swap thumbs-down for the quality number that fits: error rate on the flow, or support tickets per 1,000 users. Name it in `watch.features[].quality`.

Every number needs a metric file with a numerator, a denominator and a window, plus a canonical query in `analytics/queries/{area}/`. `/feature-launch-gate` checks this before launch, so a feature can't ship without its 3 numbers defined.

## 3. Arize evals

For each AI feature, set `watch.evals.project`. The weekly read pulls the eval pass rate, this week against last, and lists any eval that went from pass to fail. Evals live with the feature's analytics in `analytics/experiments/{area}/` or a link from `feature-index.yaml`.

## 4. PostHog or Amplitude funnels

List each funnel the team cares about in `watch.funnels` with its steps in order. The weekly read names the step with the biggest drop. Keep it to the funnels that map to a strategy goal in `product/strategy/`.

## 5. BI (optional)

If finance or leadership reads a Tableau or Power BI dashboard, link it in `watch.bi_dashboard`. The weekly read only uses it when someone drops an export in `factory/intake/raw/`.

## How drops route back to intake

This is the part most teams skip, and it's what makes the factory a loop.

1. `/software-factory watch` runs every Monday and compares each number to last week against `watch.thresholds`.
2. Every drop becomes a signal in the weekly file under "Routed to intake," with a type and the theme it most likely belongs to.
3. The intake run that follows files it in `themes.yaml` next to customer signals on the same problem. A funnel drop and three support tickets about the same step end up in one theme.
4. Prioritization ranks it with everything else. A Sentry bug skips the ranking and goes to the fix queue.

The drop gets filed without anyone having to remember. If the watch read and the intake digest disagree, the next intake run lists the gap.

## The weekly read, in one place

Each run writes `factory/watch/weekly/{YYYY-MM-DD}.md`. `/weekly-synthesis` picks it up on Friday, so the whole team sees the 3 numbers without opening a dashboard.
