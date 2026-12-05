# Homelab AI notes

Field notes from a small self-hosted lab: a handful of old PCs, a few GPUs, Home Assistant, and a home assistant agent that talks and acts. Everything here was built and measured by one person with AI help (Claude Code), and **we are looking for contributors, reviewers and people who have tried similar things**. Open an issue or a discussion, even for a one-line remark.

*Français : ce dépôt rassemble des notes de terrain d'un petit labo maison (vieux PC, quelques cartes graphiques, Home Assistant, un agent vocal). Tout est anonymisé. On cherche des contributeurs et des retours, ouvrez une issue.*

**Start with [what-failed-save-your-time](docs/what-failed-save-your-time.md)**: everything we tried that did not work, APIs included, so you do not repeat it.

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
| [home-agent-and-delegation](docs/home-agent-and-delegation.md) | A home agent that delegates to cheap models and checks the proof |
| [virtual-city](docs/virtual-city.md) | A virtual Atlantis-style city as the human-AI interface and registry |
| [replicators-vision-and-safety](docs/replicators-vision-and-safety.md) | Friendly 'replicators': mechanisms, brakes, thermal and load rules |
| [nanite-experiments](docs/nanite-experiments.md) | CPU/GPU nanite tests, compression, memory, voting: results and failures |
| [ideas-about-mind-2500-years](docs/ideas-about-mind-2500-years.md) | History of theories of mind (Antiquity to 2026) and what they suggest for engineering; AI-compiled, unverified |
| [ensemble-architecture-and-tests](docs/ensemble-architecture-and-tests.md) | Ensemble-of-specialists architecture, tests with abandon criteria, first simulations |
| [method-and-guardrails](docs/method-and-guardrails.md) | The five states of a claim, system guard-rails, old-hardware methods |
| [agent-failure-modes](docs/agent-failure-modes.md) | How agents fooled us (fake 30/30, 0.16 tok/s) and router pitfalls |
| [knowledge-base-hygiene](docs/knowledge-base-hygiene.md) | Keeping a 10k-note AI-written Obsidian vault usable |
| [pascal-gpu-notes](docs/pascal-gpu-notes.md) | llama.cpp on an old 24 GB Pascal card, and an open-source Rust NVIDIA driver on GTX 1070 |

License: CC BY 4.0 (notes). Reuse freely, credit appreciated.
