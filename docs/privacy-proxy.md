# Reversible anonymising proxy for cloud LLM calls

**Problem.** Agents on a home network call cloud LLM APIs through a local router. The router masked API keys but nothing masked private content (names, addresses, devices).

**Design.** A small local HTTP proxy sits between every agent and the router:
1. replaces private strings (a user-maintained list of names plus pattern-based detectors) with stable placeholders on the way out;
2. restores them in the answer on the way back (reversible);
3. is **fail-closed**: if the proxy is down, agents fail instead of talking to the router directly.
Every outgoing path (new agent profile, script, friend's machine) must target the proxy, never the router.

## Measured
- Added latency about 31 ms.
- Test "in a cage": 0 leaks over 20 real conversations (small sample).

## Limits
- Only as good as the lists and detectors; free-text identifiers not on the list can leak. 20 conversations is not a proof.
- Reversible mapping means the proxy holds the secrets: protect the mapping file.

## Help wanted
- A fuzz/red-team set of private-looking strings to test leak rates.
- Streaming responses and tool-call arguments: how to restore placeholders correctly.
- Pointers to existing projects doing the same (we'd rather reuse than rebuild).
