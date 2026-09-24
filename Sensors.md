[Home](https://github.com/leonapivato/ai-assistant/wiki) → **Sensors**

**What brings the world into the assistant?**

A **sensor** brings input from the world into the hub. An **internal sensor** runs inside the hub, which **pulls** from it directly. An **external sensor** runs outside the hub, in a [spoke](https://github.com/leonapivato/ai-assistant/wiki/External-sensors#connect), and reaches the hub over a **channel**: it can **push** its input, ring a **doorbell** to say something is waiting, or be **pulled** by the hub. Only push is built today.

![An external sensor, in a spoke outside the hub, reaches the hub over a channel: it can push; a doorbell and a pull are decided but not built. An internal sensor sits inside the hub, which pulls from it directly without a channel.](images/sensors-map.svg)

A doorbell or a pull would travel over a connection the spoke opened, and a pull could return only what the spoke has chosen to release.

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

</details>
