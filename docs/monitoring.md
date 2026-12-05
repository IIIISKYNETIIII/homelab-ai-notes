# Monitoring a small fleet at a glance

Deployed on two small low-power machines: **Beszel** (hub + agents on every machine, including remote ones over a mesh VPN), **Uptime Kuma** (14 monitors), and a **Cowrie** honeypot reachable on the LAN only. Dashboard tiles were added to a launcher page.

## Notes
- On Fedora with SELinux the Beszel agent ran **without** access to the Docker socket.
- Notifications from Uptime Kuma are off until agreed (anti-spam with the home chat/notification channels).
- The data (Beszel and Kuma have readable APIs) is meant to feed a future "control room" visualisation.

## Help wanted
- Good alert thresholds for old hardware that is often asleep on purpose (see solar-aware note).
- Disk and GPU metrics in Beszel for mixed Nvidia/AMD hosts.
