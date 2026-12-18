# Software Factory: Team Working Agreement

Team: ________  PM: ________  Eng lead: ________  Designer: ________  Agreed on: ________

## The one-line version

**The PM runs the factory loop. Eng owns the coding loop.** They meet at one step, the PR.

The factory loop is the whole cycle, from a customer signal to a shipped fix and back again. The coding loop sits inside the Code step: agent drafts, reviewer checks, human approves, merge. The PM decides what goes into the coding loop and checks whether it worked for users once it comes out. Eng decides how it gets built and whether it's safe to merge.

## Who owns each step

| Step | Owner | What they do | What the other side does |
|---|---|---|---|
| 1. Strategy | PM | Runs `/software-factory intake`. Keeps `themes.yaml` honest. Lines signals up against the strategy in `product/strategy/` | Eng posts anything they hear (on-call, support escalations) to the signals channel |
| 2. Prioritize | PM | Runs `/software-factory prioritize`. Owns the order and the cut line | Eng lead reviews any item that touches an eng-only path, inside the review window |
| 3. Prototype | PM + design | Divergent prototypes, a pick, feedback from real or synthetic users | Eng flags anything that can't ship as prototyped before sign-off |
| 4. Code | Eng | Coding agents, PRs, CodeRabbit or Claude review, human review, merge, deploy | PM drafts PM-column fixes per `pm-eng-contract.md`, never merges, never deploys |
| 5. Watch | PM | Runs `/software-factory watch` every Monday. Routes drops into intake | The alerts owner triages Sentry in the alerts channel the same day |

## Stakeholder review

Some items need a yes from someone outside the team before they get built. The triggers and the people are in `factory-config.yaml#stakeholders`.

- The prioritization job lists each one with a one-sentence ask and a due date.
- The reviewer has `review_window_days` to answer. A comment in the ranking file or a reply in the signals channel both count.
- If the window passes with no answer, the PM makes the call and logs it with `/decision-log-entry`. Silence is a decision, so it gets a record.
- If a stakeholder's answer changes the order, that also gets a decision log entry.

## Cadence

| When | What | Who |
|---|---|---|
| Monday morning | Watch read, drops routed to intake | PM |
| Monday | Intake, then prioritization | PM |
| Tuesday | Stakeholder reviews due (default window) | Reviewers |
| Every day | Alerts channel triaged | Alerts owner |
| Every PR | CodeRabbit review, human review on high-risk paths | Eng |
| Friday | `/weekly-synthesis` picks up the week's factory files | PM |

## The rules we both keep

1. Every agent PR gets a human review before it merges. No exceptions.
2. The PM never pushes to `main` and never deploys.
3. CodeRabbit never approves a PR that touches a CODEOWNERS path. A named human does.
4. Nobody deletes a Sentry report to make an alert go quiet.
5. A fix counts as done once the watch read shows it held.
6. Nobody pastes secrets or customer data into a prompt, ticket or PR.

## When we revisit this

After the first ________ factory cycles, or in ________ weeks, whichever comes first. Bring the fix queue length and the stakeholder review times.

Signed: PM ________  Eng lead ________
