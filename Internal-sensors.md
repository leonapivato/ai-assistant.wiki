[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Sensors](https://github.com/leonapivato/ai-assistant/wiki/Sensors) → **Internal sensors**

## What senses the world from inside the hub?

An **internal sensor** runs inside the hub and notices that something has happened which the assistant should hear about, like the way a human senses time passing. What it notices is new input, so it arrives on a [channel](https://github.com/leonapivato/ai-assistant/wiki/Channels) like any other sensor's: the hub states where it came from, and nothing in it can claim to be the user.

```mermaid
flowchart LR
    subgraph H["Hub"]
        IS["Internal sensor"] --> CH(["Its channel"])
        CH --> A["Processing an activation"]
        R[("The hub's own records")] -->|"read directly,<br/>no channel"| A
    end
    click CH "https://github.com/leonapivato/ai-assistant/wiki/Channels"
    click A "https://github.com/leonapivato/ai-assistant/wiki/Activations"
    style H fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef unbuilt stroke-dasharray: 5 5
    class IS,CH unbuilt
```

## Sensing is not looking up

**Only something new needs a sensor.** An internal sensor reports a change: a moment the assistant was waiting for has come. Reading what the hub already holds, such as its memories or the current time, is not sensing: it is a direct read, with no sensor and no channel. See [what crosses a channel](https://github.com/leonapivato/ai-assistant/wiki/Channels#what-crosses-a-channel).

## Example

The user asks to be reminded on Friday to book a campsite. Setting the reminder is an action inside the assistant: it is written to the hub's own records, with no channel and no actuator. On Friday an internal sensor notices the reminder has come due and puts it on the timer's channel, which starts an [activation](https://github.com/leonapivato/ai-assistant/wiki/Activations). The reminder informs that activation but authorizes nothing by itself; booking the campsite still needs the user.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [External sensors](https://github.com/leonapivato/ai-assistant/wiki/External-sensors) | The other kind: sensors that run outside the hub. |
| [Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels) | What crosses the hub's edge on a channel, and what stays inside. |
| [Activations](https://github.com/leonapivato/ai-assistant/wiki/Activations) | What new input on an activating channel starts, and why only the user carries authority. |

<details>
<summary>Sources and verification</summary>

Checked against [71a4ac3c](https://github.com/leonapivato/ai-assistant/commit/71a4ac3c) on 2026-10-04.

- An internal sensor bringing new input on a channel, the hub reading its own records directly, setting a timer as an action inside the assistant, and a timer coming due starting an activation: **Direction, not ratified** (owner, 2026-09-26, 2026-09-28 and 2026-10-04; [Activations](https://github.com/leonapivato/ai-assistant/wiki/Activations), [Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels#what-crosses-a-channel)). No internal sensor or timer channel exists, and user timers are not built; the hub's internal scheduler runs background jobs only ([`scheduler.py`](https://github.com/leonapivato/ai-assistant/blob/71a4ac3c/src/ai_assistant/service/scheduler.py), ADR-0083 §§7–9).
- Input other than the user's own informs but cannot authorize: as on [Activations](https://github.com/leonapivato/ai-assistant/wiki/Activations).
- Built: readers run inside the hub with no caller of their own and bring new content in without a channel ([ADR-0093](https://github.com/leonapivato/ai-assistant/blob/71a4ac3c/docs/adr/0093-a-sensor-reads-a-source-and-proposes-what-it-read.md) §1, renamed by [ADR-0095](https://github.com/leonapivato/ai-assistant/blob/71a4ac3c/docs/adr/0095-the-read-only-seam-is-a-reader-and-its-weight-stays-in-core.md) §1; wired in [`composition.py`](https://github.com/leonapivato/ai-assistant/blob/71a4ac3c/src/ai_assistant/app/composition.py)). Under this direction a reader that brings new input is an internal sensor whose input arrives on a channel; how is left to the channel design ([#2578](https://github.com/leonapivato/ai-assistant/issues/2578)).

</details>
