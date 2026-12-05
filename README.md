# Homelab AI notes

Field notes from a small self-hosted lab: a handful of old PCs, a few GPUs, Home Assistant, and a home assistant agent that talks and acts. Everything here was built and measured by one person with AI help (Claude Code), and **we are looking for contributors, reviewers and people who have tried similar things**. Open an issue or a discussion, even for a one-line remark.

*Français : ce dépôt rassemble des notes de terrain d'un petit labo maison (vieux PC, quelques cartes graphiques, Home Assistant, un agent vocal). Tout est anonymisé. On cherche des contributeurs et des retours, ouvrez une issue.*

Each note says what works, what was measured, what is **not** verified, and where help is wanted. Nothing here is a finished product.

| Note | One line |
| --- | --- |
| [kinect-sleep-lights](docs/kinect-sleep-lights.md) | Depth-only Kinect presence: turn off lights and TV when you fall asleep on the sofa |
| [privacy-proxy](docs/privacy-proxy.md) | Reversible anonymising proxy in front of cloud LLM APIs, fail-closed |
| [solar-aware-fleet-power](docs/solar-aware-fleet-power.md) | Sleep/wake old PCs from Home Assistant switches (config + relay + script), to follow the sun |
| [battery-and-water-heater](docs/battery-and-water-heater.md) | Night charging of a Marstek battery around the water heater, with safety limits |
| [voice-assistant](docs/voice-assistant.md) | Wake word, speech-to-text, LLM, TTS and Home Assistant actions with a safety whitelist |
| [monitoring](docs/monitoring.md) | Beszel + Uptime Kuma + a LAN-only honeypot on a small fleet |
| [tiny-programs-experiments](docs/tiny-programs-experiments.md) | Small evolved programs ("nanites"): compression, signing, specialists, including negative results |
| [pascal-gpu-notes](docs/pascal-gpu-notes.md) | llama.cpp on an old 24 GB Pascal card, and an open-source Rust NVIDIA driver on GTX 1070 |

License: CC BY 4.0 (notes). Reuse freely, credit appreciated.
