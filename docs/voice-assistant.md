# Home voice assistant: wake word, STT, LLM, TTS, Home Assistant actions

## Chain
Kinect microphones -> wake word -> speech-to-text on a GPU (a French distil-large-v3 model in CTranslate2 int8, about 0.8 s) -> local LLM -> warm XTTS text-to-speech with barge-in.
Conversation mode: listens 6 s, ends on "thanks/that's all", up to 8 turns.

## Actions on the house
- Home Assistant calls for lights etc. Dangerous devices (servers, UPS, router) are **not controllable at all**, on purpose.
- Plan: one file listing devices with three levels (free / needs voice confirmation / forbidden). Dangerous actions need a spoken confirmation.
- The agent framework's own API was too slow for voice, so the voice path talks to the LLM server directly.
- The assistant can also report the state of the lab by voice from a periodically refreshed status text, injected by keywords.

## Limits
- The generic "any device" layer works in text tests but **was not validated by voice**.
- After any microphone/USB reset restart the wake-word service before blaming the model.

## Help wanted
- Better wake word and false-trigger handling in a noisy living room.
- A safe permission model for voice-controlled devices.
