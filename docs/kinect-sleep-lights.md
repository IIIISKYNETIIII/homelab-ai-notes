# Depth-only Kinect: presence and "fell asleep on the sofa" actions

**Goal.** The owner often falls asleep in the living room with the TV and light on. An old Kinect (depth camera + microphone array) can notice that without recording any image.

## What runs
- A small service reads **depth only** (no RGB image, no skeleton/pose model) and publishes three Home Assistant entities: presence, "room occupied", distance in metres.
- The background depth map is learned once and postures (standing / sitting / lying) were calibrated on the owner. If the tilt motor angle changes, the background must be rebuilt.
- Rule: only when **lying down** and **no movement for 20 minutes**, the voice assistant asks for confirmation; if nobody answers within 30 s, it turns off the living-room light and the set-top box (which puts the TV on standby through HDMI-CEC). Never the power strip with the PC and other equipment. Sitting still does nothing (typing at a PC looks like sitting still).
- A kill switch (environment variable) and a journal of every action exist.

## Status and honest limits
- Posture/presence working; the sleep rule is configured but **the first real trigger has not been observed yet**.
- The movement threshold (1.5 %) is a guess that needs a measurement at rest.
- After any USB reset of the Kinect, the wake-word process kept a stale audio device descriptor and burned ~90 % CPU. Restarting that service fixes it; an automatic watchdog is proposed but not written.

## Help wanted
- Better "asleep" detection from depth (breathing micro-motion?) instead of a fixed immobility timer.
- A cleaner way to handle Kinect USB re-enumeration.
- Ideas for privacy review: this design keeps no images, can others confirm no side channel is left?
