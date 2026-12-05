# Nanite experiments on CPUs and GPUs: measurements, including the ones that went the wrong way

Small, single-lab results; always quote the **difficulty level** with a score.

## Per-machine algorithm diversity
Since late Nov each machine runs a different engine variant (reference, +boost, no lexicase, no constants...), results shared over the link, compared after ~6 h.

## GPU test (two GTX 1070, 15 min)
- Engine on GPU (Taichi/CUDA): evaluation, lexicase selection, crossover and mutation all on the card, same 11-op language as the CPU Rust engine.
- GPU0: 22926 generations, reached level 100 situations, final ~0.83. GPU1: 3882 generations, reached level 400 (4x costlier per generation), final ~0.52. **Later correction:** GPU1 had fallen from 0.728 to 0.5345 at level 100, and generalisation (400/2500) was 0.21/0.03 and 0.25/0.04: a real drop, not noise.
- A reference score of "0.89" in older reports was measured at the **easiest** level (6 situations); real recent scores at the current hard level (90000 situations) are much lower, sometimes negative.
- Verdict so far: GPU nanites not shown useful; kept off by default.

## Compression / genome
- Evolved zstd dictionary judged by real zstd: 64,097 B vs 79,408 B for zlib-9 (-19 %) and 65,802 B for a trained dictionary (-2.6 %), on unseen files, reproducible on five machines. A GPU as judge was bad (1.2 %).
- Genome base-61 simulation with 1M nanites: 0 % silent misrouting. Evolution over 150 s: about 2 % vs zlib-9, plateau in ~15 s. Crossover between different lineages: 0/120. Population of 1000 from one lineage: negligible gain.
- Program compression with a dictionary: 5.5x, exact round trip, but still worse than zlib+dictionary on source.
- Signed packets: 4320/4320 tampered refused, 0 false acceptance.

## Language and team simulations
- Evolving an invented language for 55 min on two GPUs: islands scored 0.67-0.69 and 0.32-0.37 vs controls 0.46 and 0.20 at 400 situations (about x1.5-1.7). A "teachers" team was no better than nanites alone (high noise).
- Memory (simulation, 36 tasks, 4 lineages): none 9.4; individual 15.5; **collective 21.9**, and cheaper. On real RTC code collective memory scored 21.5/36 vs 13 individual and survives reload; a poisoned entry cost -50 % without verification and was recovered with it. **It did not help on never-seen problems.**
- Voting among "crab" nanites with a "queen" organism: disagreement spots a faulty member (98.6 % at 20 decisions) but **does not improve accuracy**.

## Why the plateau? (open)
Champions are near-clones (correlation 0.927) and accuracy plateaus around 97 %: hypothesis that the limit is diversity of data/language/architecture, not computing power. A 24 h experiment to test it was started; no result yet.

## Help wanted
- A statistical protocol (more runs, confidence intervals) and a view on why block results are all-or-nothing.
- Prior art on quality-diversity / novelty search for tiny program evolution.
