# A virtual "city" as the human-AI interface (Atlantis-themed)

**What it is.** A large virtual city, modelled on the Stargate Atlantis city, whose rooms are consoles onto the real home lab: machines, services, cameras, the voice assistant, monitoring. It is an **interface**, not a game and not a claim about machine consciousness.

## Principles
- **One truth, two views:** a visible form for the human (who understands visuals better) and a structured state for the AIs. Problems are diagnosed from inside the city.
- **Reality or reserved:** a room whose console is not yet wired to something real stays, marked "not connected"; it is never deleted. Rooms that do not exist in the series are **reserved** for future resources. Levels: series / invented / to explore.
- **Register every new real function the same day** (source -> registry node -> screen), otherwise the city drifts from reality. We measured exactly that: the registry had 71 nodes, mostly 20 days old, while many real tools (monitoring, Kinect, backups) were missing.
- **Authorisation levels** on actions from the city: 1 read freely; 2 reversible and logged; 3 risky = explicit human approval.
- The human adapts to the city, not the AI to the real world: consoles also show the AIs' inside (their notes, streams, states). Colour codes and indicator lights borrow from telephone-exchange distribution frames.
- Control-room screens are fed by the monitoring APIs (Beszel/Uptime Kuma).

## A telephone-exchange-style address directory
Nanites and machines get addresses from a small directory modelled on the phone network (terminal strip -> transport -> exchange -> distribution -> endpoint). A "shop" flow assigns the first free slot, with unique numbers, and puts suspects under observation (never deletes them).

Mistakes worth copying as warnings: we targeted the wrong port because an old note said the directory ran there (**check which service is actually listening**); a development instance pointed at the live data folder rewrote the real directory every minute (**always set a separate data dir for dev**); registering onto an occupied slot **overwrote** the existing entry (**list taken slots first**).

## Ensemble idea (nothing applied yet)
Replace one big model with an assembly of tiny specialists plus a personality, with the city as the window onto it. A 12-layer architecture and a catalogue of theories were drafted from about 34 web searches; the hypothesis to test is Ashby's requisite variety. So far, **voting among nanites did not improve accuracy** (measured).

## Help wanted
- Review of the principle "same truth, two views": tooling for generating both from one registry.
- Ideas for an honest status vocabulary (real / not connected / reserved) in UIs.
