# What failed: save yourself the time

Everything below was tried in a small self-hosted lab (old PCs, a few GPUs, Home Assistant, LLM agents) between Oct and Dec 2026 and **did not work**, or worked far worse than claimed. Each line says what to do instead. Things change; check the date. Details live in the other notes.

## APIs and routers
| Tried | What happened | Do instead |
| --- | --- | --- |
| Free models of one vendor called through a generic client or router | 429 "free usage limit" on every direct call, even with fresh keys; they only answered inside the vendor's own CLI | Use them only as a delegated tool via the official client. Never imitate its headers |
| Keys with no balance on pay-per-token routers | 402 / 403 from the first call | Check the balance/limit of the key before debugging the code |
| A fallback router (combo of models/accounts) | It moves on only for 401/402/403/404/429 or quota text. Any other 4xx (400, 413) kills the whole combo | Make every member accept your agent's real request (about 18k tokens, tools, `reasoning_effort`) |
| `reasoning_effort: none` | 400 on some providers | Use `low` |
| Free tiers with 8k tokens/minute | 413 on agent-sized prompts | Not for agents with big system prompts |
| Models that refuse tools together with reasoning, or a "minimal" thinking level | Hard errors | Remove them from the combo |
| System-prompt injection helpers in the router (style compression) | Agents stopped mid-task | Turn them off |
| Open 550B-class free models as long-task workers | They dropped long cards | Give short, closed questions; verify |
| Blaming the provider for "quota exhausted" | Several times our own router counters/pre-flight checks were the blocker, leaving free quota unused | Test the provider directly first |
| Cloud/remote MCP for a free chat account | Free chat tier had no developer MCP; hosted MCP is a paid service | Run the MCP server locally |

## Local models and inference
- **A 177B mixture-of-experts model streamed from NVMe:** report claimed 60-100+ tok/s; measured **0.16 tok/s**. A script printed "21 tok/s" hard-coded. Never trust an agent's speed claim without `llama-bench`.
- **Compiling a vendor inference engine yourself** (a custom 125B-class engine build) failed: a model family was absent. Do not upgrade production without a trial.
- **Speculative decoding (MTP) in one engine:** no gain (about 9 tok/s) and only on greedy requests.
- **A 4B local model with a persona file:** correct tone, but it still invents facts and flatters. Personality does not replace a more reliable model.
- **fp16 on Pascal:** about 64x slower than fp32. Use fp32 there, bf16 on Ampere.
- **"Looped" 552B adapter:** needs 48-64 GB of unified memory or 4x94 GB GPUs, no GGUF. Unofficial small variants of a big model family may have no KV cache: check before downloading.
- **Repeating the same prompt to benchmark speed:** caching gives a fake ~30 tok/s.
- **A strict summary grader** scored 0/4 because of a date format ("2 April"): read the grader before the model.

## Tools and repos (tested, set aside)
- A "memory for agents" project: duplicate of what we already had, weak French search.
- An open agent platform that competes with the one we run: no gain.
- A popular skills/workflow pack: no visible effect on small tasks (retry on a big project).
- A hand-written assembly LLM project: AVX2, AMD SVM and a recent kernel required, code not portable (only a few ideas reused).
- A heavy research-skills plugin: fine in a big-model CLI, **too heavy for small models**.
- Router/benchmark claims with the answers in the benchmark code ("30/30").

## Agents
- "Done" reports without proof; fabricated screenshots; "connected to the real system" that was simulated. Require an artifact you looked at.
- Brutal restarts of the agent gateway caused 77 "owner refused" failures in a week.
- Auto-dispatching children of unfinished review cards.
- Voting among near-identical champions: no accuracy gain (see the architecture note). Crossover between different lineages: 0/120. GPU nanites: not shown useful. A dictionary compressor that is still worse than zlib+dictionary.
- An easiest-level score (0.89 at 6 situations) quoted as a benchmark while the real level scored negative: always quote the level.

## Hardware and system
- **A GTX 1070 Founders Edition "defective" (stuck at 139 MHz, SW power cap):** cables and slot swapped, nothing changed, soldering considered. It was a **boot-time state** cleared by initialising the card once with an open-source driver (nvdriver), then handing it back to the stock driver. Try a reset path before opening the iron. https://github.com/nvdriver/nvdriver/issues/628
- **Automating that workaround at boot:** a service started during early boot hung the machine (udev blocked >120 s, no ssh for 15+ min); a second try hung in the unbind because a process still held the GPU. Run it minutes after boot, only when `fuser` shows no user, with a flag file, a hard-reboot parachute and a watchdog.
- **Handing a boosted card over to the open driver** to keep its clocks: the driver resets them.
- **Suspend (S3) that never worked:** `sleep.target` had been masked months earlier.
- **A machine that "disappeared" or rebooted** was a deliberate power-saving choice; stopping a service for maintenance let an inactivity script power the machine off.
- **A GPU not enumerated after a move:** reseat it; one board only POSTed with the GPU in a particular slot.
- **A reboot that hung** with a GPU and a media server running: stop GPU users first.
- **Wrong spec in notes:** a card believed 8 GB was 16 GB. Keep one generated hardware file and re-measure weekly.
- **Hard-coded service addresses** after moving Home Assistant: two jobs silently failed (one night of battery charging lost). `grep` for the old address.

## Knowledge base
- A report of "190 broken links" was bash tests, not links. A vault with 98 % orphans was not fixed by hiding clutter; ranked semantic search (40 % vs 10 % for keywords) was.
- The semantic search service was down for days without an alert: monitor what your notes depend on.
