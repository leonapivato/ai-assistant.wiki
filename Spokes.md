[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → **Spokes**

**What is a spoke?**

A **spoke** is a separate program that connects to the hub from the edge. It can host [external sensors](https://github.com/leonapivato/ai-assistant/wiki/External-sensors) and actuators; today every spoke carries a conversation, so it senses what you say and writes the reply.

## What every spoke follows

- **It opens the connection.** The hub never connects to a spoke; anything the hub sends a spoke travels over a connection the spoke opened.
- **It is admitted first.** On the hub's machine a spoke connects through a local socket. From another machine it needs two facts, neither enough alone: it is at the network identity you enrolled at the hub, and it presents the credential that enrolment created.

## Spokes today

| Spoke | What it carries |
| --- | --- |
| **Command line** | Typed conversation. |
| **Browser gateway** | Typed and spoken conversation. The browser talks to the gateway, and the gateway is the spoke that connects to the hub. |

## Related pages

| Page | What you'll understand |
| --- | --- |
| [External sensors](https://github.com/leonapivato/ai-assistant/wiki/External-sensors) | What a spoke senses. |
| [Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels) | The path between a spoke and the hub. |
| [Actuators](https://github.com/leonapivato/ai-assistant/wiki/Actuators) | How decisions leave the hub, including replies to a spoke. |

<details>
<summary>Sources and verification</summary>

Checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-23.

- Connection direction: [ADR-0094](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0094-client-sensor-and-actuator-are-profiles-of-one-spoke.md) §2 ("Every connection between the hub and a spoke is established by the spoke").
- Admission: [ADR-0124](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0124-the-hop-is-a-third-egress-boundary-and-a-device-is-admitted-by-two-facts.md) (two independent facts; the overlay network, Tailscale first) and the [remote hub guide](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/guide/remote-hub.md).
- Spokes: [command line](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/interfaces/cli.py) and [browser gateway](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/interfaces/gateway/server.py). No standalone sensor or actuator spoke exists.

</details>
