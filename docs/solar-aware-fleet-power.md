# Sleep and wake old PCs from Home Assistant, following the sun

**Idea.** Old PCs are only powered when there is solar surplus. Home Assistant buttons put each machine to sleep or wake it.

## How it is wired
Home Assistant switch -> REST command -> small relay service -> a script that does sleep (S3) or Wake-on-LAN. Two machines (the home server and the relay) are excluded on purpose. A GPU machine refuses to sleep while its model server is busy.

## Findings
- On one machine S3 never worked because `sleep.target` had been masked months earlier. Unmasking it and a `rtcwake` test fixed sleep. **Wake-on-LAN from S3 is not tested yet.**
- Lesson for monitoring: a machine that is silent or rebooted is often a deliberate power choice, not a failure. Diagnose with that in mind before "repairing" it.
- Home Assistant config was edited through the container (no direct write access to its config volume); `rest_command`/`template`/`rest` can be reloaded without a restart; a dashboard can be created through the websocket `lovelace/dashboards/create`.

## Help wanted
- Automation that reads the solar production sensor and decides which machine to wake, with hysteresis.
- Safe shutdown ordering for machines that host services others depend on.
