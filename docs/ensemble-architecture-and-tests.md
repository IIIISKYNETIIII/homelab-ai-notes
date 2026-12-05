# An "ensemble of specialists" architecture, with tests and abandon criteria written first

Idea: instead of one big model, an assembly of tiny specialists plus a personality, with a visual interface on top. Nothing here is built yet, except the measurements below. Tests and **abandon thresholds are written before running them**.

## Layers (each replaceable)
1. **Language:** language models (small local, mid-size, big, cloud via a privacy proxy) as the front end.
2. **Identity:** a text file for the character exists; the gap was coverage (the voice path used a short prompt without it).
3. **Global workspace:** specialists propose coalitions; a band-limited channel keeps the winner and broadcasts it (directory service + sharing server; the visual city is the window).
4. **Specialists:** tiny programs per block (mixture-of-experts), append-only genome, memory that grows, an "assembler/teacher" that combines modules. **Do not rely on voting for precision** (measured).
5. **Attention schema:** each specialist holds a small model of what is attended; ablation test.
6. **Predictive loop:** predict the result before acting, measure the gap after; the gap is a learning signal and an alarm.
7. **Two-speed memory:** awake = fast writing; night = consolidation, de-duplication, forgetting.
8. **Useful vulnerability:** own resources to maintain, thermal brakes kept, real cost of errors.
9. **Identity as process:** the identity text is rewritten each night.
10. **Requisite variety:** measure correlation between specialists; aim for decorrelated ones before voting.
11. **Good regulator:** the visual model of the fleet must track reality; model/reality gap = alarm.
12. **Guard-rails:** quarantine by disagreement, signed packets, three action levels, human approval before any write to production.

## Tests and abandon criteria (written before)
- Global broadcast: info picked up by X % of specialists; abandon if no gain beyond noise (n >= 5 seeds).
- Recurrence: with vs without feedback loop. Attention schema: with/without model on a cooperation task.
- Prediction: does the predicted/real gap shrink over time? Calibration: stated confidence vs accuracy.
- Two-speed memory: 10 known-answer questions on 431 notes, before/after consolidation.
- Variety: repeat the real vote with deliberately decorrelated champions; abandon if there is still no gain (reference 0.514 vs 0.531).
- Originality (reply to Lovelace): unseen problems with a growing vs frozen memory (12/12 vs 3.75/12 in simulation; redo on non-boolean tasks).
- Always report the difficulty level with the score; several seeds; new worlds separate from known worlds.
- **Passing these would not establish consciousness** (IIT and biological naturalism would say no): they measure architecture.

## Measured so far
**Works:** a collective memory of modules that grows (12/12 on level-2 problems vs 3.75/12 frozen, simulation, boolean tasks; 12/12 on unseen problems with an assembler + memory vs 3.2/12 without). A poisoned entry cost 50 % without verification and was recovered with it. Genome as a control layer: 0 % silent misrouting vs 24-63 % for the previous routing on a wrong digit. Signed packets: 4320/4320 tampering refused. Faulty-node detection by disagreement: window 5 -> 90 %, 20 -> 98.5 %, 50 -> 100 %, false accusations about 0 %. Identity text injected into a 4B model: informal address, short answers; without it formal address 6/8.
**Fails or unproven:** voting among 4 near-identical champions is **not** more accurate (0.514 vs 0.531 alone; 0.733 vs 0.748 on another set). New worlds about 0.1 under target. Crossover between different lineages 0/120. Memory does not help where no assembler combines modules. A 4B local model still invents and flatters, even with the right character.

## Simulations (one machine, low priority)
- **Ashby on the real vote** (8 champions x 2 seeds, 140 crabs of 4): vote 0.514, average champion 0.531, best of the crab 0.543. Pairwise correlation of successes **0.927** (0.943 same model family, 0.916 different): near clones whatever the LLM. If errors were independent the vote would reach 0.655, but that is an optimistic ceiling (shared hard cases). Within the observed range the gain even rises slightly with correlation (Spearman +0.42). **Hypothesis made plausible, not confirmed:** no truly decorrelated champions yet.
- **Global workspace toy model** (20 seeds, 16 narrow experts): best single 0.284, vote 0.357, workspace (most confident wins) 0.470, perfect-routing ceiling 0.638. With correlated experts the workspace (0.369) equals the vote (0.354): combination cannot help without variety. With very noisy confidence the workspace falls below the vote (0.337): **calibration is the bottleneck**. The learned attention schema (0.307) was inconclusive because of a granularity mismatch with the toy.
- **Note retrieval:** keyword search found the expected note in 10-12 % of 60 title-based queries; hiding the clutter did not help (the bottleneck was the script's 60-line cut-off); **semantic search 40 % (12/30)**. Caveat: different cut-offs, small samples.

## Limits
34 web searches, no primary source read; simulations with boolean tasks and few seeds (n=2 in places); the real quality of memory tools we considered (Mem0 and others) is unverified.
