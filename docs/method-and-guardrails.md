# Method and guard-rails that each cost us a measurement

## The five states (never confuse them)
Every claim is one of: **FACT** (measured/read) | **HYPOTHESIS** | **TEST** | **RESULT** | **CONCLUSION**.
Rules learned the hard way:
- An absurd number: suspect the **measurement and the reference** first.
- Never conclude "unavailable" from one test.
- "It runs" is not "it works": require the artifact.
- A control is a relation, not a snapshot. Storing is not using.
- An agent's description of itself is not evidence. An instrument must verify itself. Never fabricate.
- Measure before **and** after an optimisation. The observer loads the observed.

## Guard-rails (system level)
- On a Wayland desktop, never restart the display manager or the user session from a script: DRM leases are destroyed and the screen freezes. Use `daemon-reload` and announce a future reboot instead.
- Under strict SELinux, a systemd `ExecStart` pointing into a Docker volume fails with 203/EXEC at boot. To read a host model from a container add `--security-opt label=disable`.
- Keep production ports separate from test ports (tests >= 18000): a bind conflict can be silent.
- Any router change: try a **test router on a test port first**; production services only with approval.
- Deployment: simulate in a throw-away container -> measure -> **parachute** (verified backup + written way back).
- A risky experiment (new engine, unknown config, autonomous agent trying a modification) goes first into `docker run --rm` with read-only volumes, then to the host only after a measured check.
- Disks: never fill a disk to 100 %. Keep the system and the model actually in use, nothing else; move the rest to a cold disk; delete what can be re-downloaded; irreplaceable custom models go cold and are never deleted.

## Old hardware: method before money
Look for the gain from the method fitted to each card before concluding you need new hardware: fp32 on Pascal (fp16 was about 64x slower there), bf16 on Ampere, Q4/Q8 quantisation, mixture-of-experts, LoRA, **grammar-constrained decisions (6-8 tokens instead of about 220, measured)**. Measure everything before adopting it.

## A learning loop for agents
A small tool records a post-mortem after each real task (task / fact / measure / failure / next), notes skills, and can export instruction->answer pairs. Reflex: after a task, write the post-mortem; unknown request -> write code -> test in a disposable container -> human validation -> new skill file. Rough threshold of about 200 entries before a first useful LoRA. Safeguards: proposed / done / verified (a controller re-reads), nothing irreversible without approval, a volunteer's machine is theirs and needs consent.
