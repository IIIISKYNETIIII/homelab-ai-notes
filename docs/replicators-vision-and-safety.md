# "Replicators" (friendly): vision, mechanisms and brakes

**Inspiration.** The mechanisms of the fictional replicators, without the urge to exterminate: assimilate new technology continuously, work as a team, evolve permanently.

## Mechanisms we try to keep
- Free multiplication; the environment is the limit, with a safety guard only.
- The best members **update the worse ones**.
- A shared "link" between machines: a small server exchanging champions between CPU/GPU nodes. The shared difficulty level advances when a node scores >= 0.85 twice in a row at the current level; history is append-only; strict IP allow-list.
- External APIs are treated as technology to absorb gradually. Training in a cage first, access to the real world by steps with approval.

## Brakes (the part to read first)
Proposed after comparing with fictional AIs, not all implemented: a global stop switch, a cap on copies, a tamper-evident journal, written rules, a fallback if the link goes down, consent. A gap we found ourselves: the **stop check was missing from the GPU script** while the CPU engine had it. Never skip a brake silently.

## Hardware safety
- Cutoffs per machine with at least 10 C below the manufacturer limit (CPU, GPU, NVMe), restart only 8 C below the cutoff; one liquid-cooled machine was set at only 2 C under the vendor case limit by explicit choice.
- Load rule: **use all cores at reduced load instead of a few at 100 %** (a concentrated load made a volunteer's PC hot; spread out, it did not). Implemented as threads = cores plus a duty-cycle percentage.
- GPUs are off for nanites by default: usefulness not demonstrated, power cost real. A phone and PCs of volunteers only with explicit consent, auto-detected but never enrolled automatically, capped at 50 % CPU, anonymised traffic only.

## Help wanted
- A review of the brakes list and how to implement an unforgeable journal on a hobby budget.
- Examples of safe self-replicating-agent designs to learn from.
