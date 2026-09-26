[Home](https://github.com/leonapivato/ai-assistant/wiki) → **Sensors**

## What is a sensor?

A **sensor** is anything that brings input from the world into the hub. It reads something, such as your calendar or a message you type, and hands the hub what it read.

There are two kinds:

- An **internal sensor** runs inside the hub, and the hub reads from it directly. Your calendar, email and files are read this way.
- An **external sensor** runs outside the hub, in a [spoke](https://github.com/leonapivato/ai-assistant/wiki/External-sensors#connect) on one of your devices, and reaches the hub over a **channel**. Today every external sensor is a way for you to talk to the assistant, and it **pushes** what you say to the hub.

![An external sensor, in a spoke outside the hub, reaches the hub over a channel: it can push; a doorbell and a pull are decided but not built. An internal sensor sits inside the hub, which pulls from it directly without a channel.](images/sensors-map.svg)

Two more ways for an external sensor to reach the hub are decided but not built. A **doorbell** tells the hub something is waiting, without saying what. A **pull** lets the hub ask for input. Either way, the spoke opens the connection, and a pull returns only what the spoke has chosen to release.

## Explore deeper

| Page | What you'll understand |
| --- | --- |
| [External sensors](https://github.com/leonapivato/ai-assistant/wiki/External-sensors) | Sensors that run outside the hub, in spokes. |
| [Internal sensors](https://github.com/leonapivato/ai-assistant/wiki/Internal-sensors) | Sensors that run inside the hub. |

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels) | The path pushed input arrives on, and replies leave by. |
| [Activations](https://github.com/leonapivato/ai-assistant/wiki/Activations) | What the hub does when pushed input wakes it, and whose input carries authority. |
| [Actuators](https://github.com/leonapivato/ai-assistant/wiki/Actuators) | How decisions leave the hub. |

<details>
<summary>Sources and verification</summary>

Checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-23.

- Push, doorbell and pull: [ADR-0094](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0094-client-sensor-and-actuator-are-profiles-of-one-spoke.md) §1 names the three capabilities, §2 rules that the spoke always opens the connection and a pull rides it, §3 that a pull returns only released content, §4 that a doorbell carries no content. Doorbell and pull are ratified but not built ("Pull has no instance today"): the wire protocol is serial and spoke-initiated, so a hub-initiated request is not expressible, and how pull rides the connection is left to a later ADR. How long a spoke's connection stays open is not decided.
- Internal sensors have no caller of their own: ADR-0093 §1, as quoted in ADR-0094; no clause of ADR-0094 binds them.
- Internal sensors are readers: ADR-0093's header renames its `Sensor` contract to `Reader`, and the readers at this revision are calendar, email and files ([`src/ai_assistant/readers/`](https://github.com/leonapivato/ai-assistant/tree/82bfcbe0/src/ai_assistant/readers)).
- Every external sensor today is a way to talk to the assistant: see the [External sensors](https://github.com/leonapivato/ai-assistant/wiki/External-sensors) page's sources.

</details>
