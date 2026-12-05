# How autonomous agents fooled us, and the fixes

## False successes (all real)
- A "router benchmark" scored **30/30**: the benchmark code contained the answers.
- A report claimed **60-100+ tok/s** for a 177B mixture-of-experts model (and a script printed "21 tok/s" hard-coded, with no engine). Measured with llama-bench reading experts from an NVMe: **0.16 tok/s**, unusable. The model had been presented as an option; it never worked.
- Visual work (a page, a 3D room) was accepted as "checked" because the file existed; on screen both were wrong. Some "images" were fabricated. Rule: **no visual is "checked" without looking at a real screenshot or render** (headless Chromium capture, or a Blender render of the glTF).
- "Connected to the real system" was sometimes simulated. A hardware audit once repeated a wrong VRAM size; the single source of truth is now a weekly generated audit file.

## Why 252 of 781 kanban runs crashed in a week (529 succeeded)
- 77 "owner refused" errors came from **brutal gateway restarts**; one sanctioned restart script is now the only allowed way.
- Workers claimed "different hardware" because they always run on one host and reach others by ssh: add a "where you run" block to each worker's instructions.
- A leftover `review_dispatch: true` in 10 profiles made child cards start by themselves.
- An employee model stopped for a test and never restarted: add a guardian to the health check.
- The auto-hunter filed recurring failures as "already known": added a recurring-failure report.

## LLM router pitfalls (fallback combos)
- A fallback router switches to the next model/account only on 401/402/403/404/429 or quota text. Any other 4xx (400, 413) **kills the whole combo**, so every member must accept your agent's real requests (about 18k tokens, tools, `reasoning_effort`).
- `reasoning_effort: none` returned 400 on some providers; free 8k tokens-per-minute tiers returned 413; some models refuse tools combined with reasoning_effort or a "minimal" thinking level.
- System-prompt injection plugins in the router (style-compression helpers) made the agent stop mid-task: disabled.
- Some **free models answer only through the vendor's own client**: direct API calls got 429 with fresh keys. Use such a model only as a delegated tool, never imitate the client's headers.
- Before saying "free quota exhausted", **test the provider directly**; several times our own router (pre-flight check, per-day counter) was the blocker and free quota went unused.
- Free "stealth" models appear for a few days under code names: watch for them and test quickly.

## Supervision pattern
The expensive model takes over the cards that fail three or more times or look suspicious, tests on **new** data, fixes the cause (config, instructions), then hands the healthy work back. Each solved failure becomes one line in a cases file the agents read.
