[Home](https://github.com/leonapivato/ai-assistant/wiki) → **Sensors**

## What is a sensor?

A **sensor** is anything that brings new input from the world into the hub. It reads something and hands what it read to a [channel](https://github.com/leonapivato/ai-assistant/wiki/Channels), the medium held by the hub that carries all new input in; a sensor never hands input to the rest of the hub directly. The hub looking up what it already holds is not sensing, and needs no sensor or channel ([what crosses a channel](https://github.com/leonapivato/ai-assistant/wiki/Channels#what-crosses-a-channel)).

There are two kinds, by where they run:

- An **internal sensor** runs inside the hub, like a human's sense of time.
- An **external sensor**, the hub's eyes and ears, runs outside the hub, on a spoke, and reaches its channel over a connection it opens.

![Channels sit inside the hub. An external sensor, outside the hub, reaches a channel in three ways: push, doorbell and pull; the doorbell and the pull are drawn dashed as not built. An internal sensor sits inside the hub, and its input also arrives on a channel.](images/sensors-map.svg)

An external sensor reaches its channel in three ways. It can **push** its input, ring a **doorbell** to say something is waiting without saying what, or be **pulled** when the hub asks for input. Whichever way, the external sensor opens the connection, and a pull returns only what it has chosen to release. A push or a doorbell on an activating channel starts an [activation](https://github.com/leonapivato/ai-assistant/wiki/Activations); a pull is the hub's own request, answered on the same channel.

## Explore deeper

| Page | What you'll understand |
| --- | --- |
| [External sensors](https://github.com/leonapivato/ai-assistant/wiki/External-sensors) | Sensors that run outside the hub. |
| [Internal sensors](https://github.com/leonapivato/ai-assistant/wiki/Internal-sensors) | Sensors that run inside the hub. |

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels) | The medium every sensor's input arrives on, and all output leaves by. |
| [Activations](https://github.com/leonapivato/ai-assistant/wiki/Activations) | What the hub does when pushed input wakes it, and whose input carries authority. |
| [Actuators](https://github.com/leonapivato/ai-assistant/wiki/Actuators) | How decisions leave the hub. |

<details>
<summary>Sources and verification</summary>

Checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-23.

- Push, doorbell and pull: [ADR-0094](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0094-client-sensor-and-actuator-are-profiles-of-one-spoke.md) §1 names the three capabilities, §2 rules that the spoke always opens the connection and a pull rides it, §3 that a pull returns only released content, §4 that a doorbell carries no content. Doorbell and pull are ratified but not built ("Pull has no instance today"): the wire protocol is serial and spoke-initiated, so a hub-initiated request is not expressible, and how pull rides the connection is left to a later ADR. How long a spoke's connection stays open is not decided.
- Internal sensors have no caller of their own: ADR-0093 §1, as quoted in ADR-0094; no clause of ADR-0094 binds them.
- Every sensor's input arriving on a channel held by the hub, internal sensors included, and a push or doorbell on an activating channel starting an activation while a pull is answered on the same channel: **Direction, not ratified** (owner, 2026-09-28; [Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels)). It replaces the earlier reading that an internal sensor is read directly, without a channel, and that the channel lies between the sensor and the hub. The picture was redrawn on 2026-09-28 to match.
- Sensing as new input only, and the hub reading what it already holds as a direct read with no channel: **Direction, not ratified** (owner, 2026-10-04; [Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels#what-crosses-a-channel)), checked against [71a4ac3c](https://github.com/leonapivato/ai-assistant/commit/71a4ac3c) on 2026-10-04.

</details>
