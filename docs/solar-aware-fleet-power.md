# Sleep and wake old PCs from Home Assistant, following the sun

**Idea.** Old PCs are only powered when there is solar surplus. One Home Assistant switch per machine puts it to sleep or wakes it.

## Wiring
Home Assistant switch -> `rest_command` -> small LAN-only relay -> script (Wake-on-LAN to wake, ssh to sleep/poweroff). A REST sensor polls the relay for each machine's up/down state so the switch reflects reality.

### Home Assistant (one block per machine, repeat)
```yaml
template:
  - switch:
      - name: "Fleet pc-a"
        unique_id: fleet_switch_pc_a
        icon: mdi:server
        state: "{{ is_state('binary_sensor.fleet_pc_a', 'on') }}"
        turn_on:  [ { action: rest_command.fleet_on_pc_a } ]
        turn_off: [ { action: rest_command.fleet_off_pc_a } ]

rest_command:
  fleet_on_pc_a:
    url: http://RELAY:8090/api/machine
    method: post
    content_type: "application/json"
    payload: '{"action": "on", "target": "pc-a"}'
    timeout: 10
  fleet_off_pc_a:
    url: http://RELAY:8090/api/machine
    method: post
    content_type: "application/json"
    payload: '{"action": "off", "target": "pc-a"}'
    timeout: 10
```
Up/down state: a `rest` binary sensor reading `value_json['pc-a'].up` from the relay's machines endpoint.

### Relay rules (the part worth copying)
- Accepts only `on`/`off` for an **allow-list** of machine names, from the local network only.
- Rate limit: one action per machine per 10 s (HTTP 429 otherwise); every action is journaled.
- Its only write power is this endpoint plus toggling known `light.*` entities. No smart plugs, no power strips.
- The two machines hosting the home server and the relay are refused in the script itself.

### Power script (simplified)
```bash
#!/bin/bash
# usage: machine.sh on|off NAME   (NAME must be in the allow-list)
A=$1; M=$2
case "$M" in pc-a|pc-b|pc-c|gpu-box|media-box) ;; *) echo refused; exit 2;; esac
case "$A" in
  on)  wake.sh "$M" ;;                                   # Wake-on-LAN magic packet, broadcast UDP/9
  off) case "$M" in
         gpu-box)   ssh "$M" '~/bin/poweroff_if_idle.sh' ;;           # refuses while the model server is busy
         media-box) ssh "$M" 'ethtool -s eth0 wol g; systemctl suspend' ;;  # suspend (S3), wake by WoL
         *)         ssh "$M" 'sudo -n systemctl poweroff' ;;
       esac ;;
esac
```
Wake-on-LAN is just `b'\xff'*6 + mac*16` sent as a broadcast UDP datagram.

## Findings
- On one machine S3 never worked because `sleep.target` had been masked months earlier. Unmasking it and an `rtcwake` test fixed sleep. **Wake-on-LAN from S3 is not tested yet.**
- Lesson for monitoring: a machine that is silent or rebooted is often a deliberate power choice, not a failure.
- Home Assistant config was edited through the container; `rest_command`/`template`/`rest` reload without a restart; a dashboard can be created through the websocket `lovelace/dashboards/create`.
- After moving Home Assistant to another host, **hard-coded addresses in scripts kept pointing at the old one** (see the battery note): grep your scripts for the old address.

## Help wanted
- Automation that reads the solar production sensor and decides which machine to wake, with hysteresis.
- Safe shutdown ordering for machines that host services others depend on.
