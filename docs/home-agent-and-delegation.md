# A home agent that delegates, with cheap supervision

Notes on running a long-lived agent (a named home assistant that orchestrates other agents and tools) on a small fleet, and on keeping the cost of the expensive model low.

## Structure
- **Long work becomes a card on a kanban board**; cheap/local/free models do it. The expensive model only **checks the evidence** and decides.
- A **controller agent validates finished cards**. When the paid delegate subscription ran out, the controller fell back to the home agent itself. The expensive model samples instead of re-validating everything.
- A **foreman profile** runs every 2 hours, may never close a card, and has an emergency stop file. If the main model is busy it falls back to a smaller one.
- Anything that leaves the network goes through the privacy proxy (see the privacy note).

## Lessons
- **An agent's report can be invented.** The checker re-measures itself; "done" without fresh proof is not done.
- Before declaring "free quota exhausted", **test the provider directly**: several times the blocker was our own router (a pre-flight check, a per-day counter), leaving 6 free accounts x 1000 requests/day unused.
- Cost: a cheaper default model with a stronger "advisor" for hard cases, context auto-compaction at 100k tokens, switch model **per conversation**, never per message (cache loss costs more).
- Tools should switch on/off by themselves from the situation (a phone-farm tool without phones just burns CPU and crashes). Prefer an automatic trigger over a manual stop.
- A weekly lesson: after a service migration, `grep` all scripts for the old address. Hard-coded addresses silently broke two jobs.

## Help wanted
- Better ways to verify agent claims cheaply (machine-checkable evidence formats).
- Experience reports on routers/budgets for free API tiers.
