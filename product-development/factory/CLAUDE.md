# Software Factory

The team's factory: one loop from customer signal to shipped fix and back. Run it with `/software-factory`.

**The PM runs the factory loop. Eng owns the coding loop.** See `working-agreement.md`.

## The loop

| Step | What happens | Where it lives | Who |
|---|---|---|---|
| 1. Strategy | Signals from every channel land under themes, lined up against `product/strategy/` | `intake/`, `themes.yaml` | PM |
| 2. Prioritize | Bugs go to the fix queue. Features are ranked by revenue at stake. Stakeholders sign off where needed | `prioritization/` | PM |
| 3. Prototype | Divergent prototypes, a pick, feedback from real or synthetic users, sign-off | `product/PRDs/{area}/`, `design/` | PM + design |
| 4. Code | Coding agent, PR, CodeRabbit review, human approval, merge | The product's code repo (`code-step.md`) | Eng |
| 5. Watch | Sentry, Arize, funnels, the weekly 3 numbers. Drops go back to Step 1 | `watch/` | PM, alerts owner |

## Files

| File | What's here |
|---|---|
| `factory-config.yaml` | Channels, owners, sources, cadence, stakeholders, watch list. Read first |
| `working-agreement.md` | Who owns each step, stakeholder review rule, cadence. Signed by PM and eng lead |
| `pm-eng-contract.md` | Which fixes a PM plus agent may draft, which stay eng-only |
| `themes.yaml` | Signal theme registry. Every signal lands under a theme |
| `code-step.md` | CodeRabbit constitution, CODEOWNERS for high-risk paths, branch protection |
| `intake/{date}-intake.md` | Each intake run's digest. `intake/raw/` is gitignored for exports with PII |
| `prioritization/{date}-ranking.md` | Each prioritization run: fix queue, ranked themes, cut line, stakeholder asks |
| `watch/watch-setup.md` | Sentry alerts, the 3 numbers, Arize, funnels, and how drops route back |
| `watch/weekly/{date}.md` | Each Monday's watch read |

## Read order

| Query | Read order |
|---|---|
| *"What are customers asking for?"* | Latest `intake/` digest, then `themes.yaml` |
| *"What are we building next and why?"* | Latest `prioritization/` ranking |
| *"Can a PM draft this fix?"* | `pm-eng-contract.md` |
| *"Did last week's fix hold?"* | Latest `watch/weekly/` file |
| *"Who owns alerts?"* | `factory-config.yaml#alerts` |

## Rules

1. Every run writes a dated file. Never edit an old one, write a new one.
2. No invented numbers. A source that isn't connected shows as `NOT CONNECTED`.
3. Revenue at stake comes from `portfolio.yaml#arr_band` only.
4. When the order changes because of a stakeholder, log it with `/decision-log-entry`.
