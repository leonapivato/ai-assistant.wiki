[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Sensors](https://github.com/leonapivato/ai-assistant/wiki/Sensors) → **External sensors**

## What is an external sensor?

An **external sensor** runs outside the hub, on a **spoke**, a program at the edge such as a chat app. It **connects** to the hub and attaches to a [channel](https://github.com/leonapivato/ai-assistant/wiki/Channels) the hub holds, **sends** what it senses on that channel, and **keeps** nothing that matters.

```mermaid
flowchart LR
    S["External sensor<br/>on a spoke"] -- "1 · connect and attach" --> C
    S -- "2 · send" --> C
    subgraph H["Hub"]
        C(["Channel"])
    end
    click C "https://github.com/leonapivato/ai-assistant/wiki/Channels"
    style H fill:#dbeafe,stroke:#2563eb,color:#172554
    style C fill:#fdf2f8,stroke:#db2777,color:#831843
```

## Connect

- **It opens the connection.** An external sensor always reaches out to the hub, never the other way round; anything the hub sends back travels over a connection the sensor opened.
- **It proves where it is and what it holds.** On the hub's own machine it connects locally. From another machine it brings two facts, neither enough alone: it is at the network identity the user enrolled at the hub, and it presents the credential that enrolment created.
- **It reaches only the channels the hub lets it.** Which channels a spoke may attach to is decided at the hub; the spoke cannot name its way onto another.
- **It can lose its place.** If its device is revoked at the hub, it is no longer let in and its open connections close.

## Send

An external sensor provides its input in one of three ways:

| | What the sensor does |
| --- | --- |
| **[Push](https://github.com/leonapivato/ai-assistant/wiki/Push)** | Sends its input on a channel it is attached to |
| **Doorbell** | Signals that something is waiting, without sending it or saying when it happened |
| **Pull** | Answers when the hub asks, over a connection the sensor opened, with only what it has released |

- **It sends only what it has released.** Nothing leaves the sensor that it has not chosen to send.
- **It detects; it does not interpret.** A sensor may decide whether to send, by detecting speech, a wake word or a threshold. It may not decide what the input means: no summarizing, classifying or extracting facts. That is left to the hub, which is why speech is sent as audio and the channel's medium turns it into text.
- **It claims no standing.** A sensor cannot say how far its input should be trusted; that is decided at the hub ([Activations](https://github.com/leonapivato/ai-assistant/wiki/Activations)).

## Keep

**Nothing that matters stays with the sensor.** An external sensor may hold temporary state, such as a rolling capture buffer, bounded in size and age and discarded continuously. That state is never authoritative: nothing depends on it, and none of it counts as sent until the sensor releases it.

## Explore deeper

| Page | What you'll understand |
| --- | --- |
| [Push](https://github.com/leonapivato/ai-assistant/wiki/Push) | What a push carries, and what comes back. |

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels) | The medium an external sensor's input arrives on, held by the hub. |
| [Activations](https://github.com/leonapivato/ai-assistant/wiki/Activations) | What happens when pushed input arrives, and whose input carries authority. |
| [Internal sensors](https://github.com/leonapivato/ai-assistant/wiki/Internal-sensors) | The sensors that run inside the hub. |

<details>
<summary>Sources and verification</summary>

Checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-23.

- Terms: this page says "external sensor" where ADR-0094 says "spoke" (the program at the edge that hosts the sensor and opens the connection). Spokes at this revision: [command line](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/interfaces/cli.py) (text) and the [browser gateway](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/interfaces/gateway/server.py) (text and speech); informational events ([ADR-0274](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0274-channel-input-and-reply-contract.md) §2 and §7) are accepted from any admitted caller, and no shipped spoke sends one.
- Spokes: [ADR-0094](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0094-client-sensor-and-actuator-are-profiles-of-one-spoke.md) §2 ("Every connection between the hub and a spoke is established by the spoke"); admission by [ADR-0124](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0124-the-hop-is-a-third-egress-boundary-and-a-device-is-admitted-by-two-facts.md) (two independent facts; the overlay network, Tailscale first) and the [remote hub guide](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/guide/remote-hub.md). No standalone sensor or actuator spoke exists.
- Push, doorbell and pull: [ADR-0094](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0094-client-sensor-and-actuator-are-profiles-of-one-spoke.md) §1 (the three capabilities), §2 (pull rides a connection the spoke opened), §4 (a doorbell carries no content and makes no claim about when its source spoke). Doorbell and pull are not built.
- Revocation: `ai-assistant-device revoke` in the [remote hub guide](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/guide/remote-hub.md) ("stops the hub admitting that device and closes the connections it currently holds").
- A spoke attaching to channels the hub holds, reaching only those the hub allows, and the channel's medium turning speech into text: **Direction, not ratified** (owner, 2026-09-28; [Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels)). In the code each input names its target channel, which the hub validates ([ADR-0274](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0274-channel-input-and-reply-contract.md) §3). Only text channels are supported for now ([#2578](https://github.com/leonapivato/ai-assistant/issues/2578)).
- Temporary edge state: [ADR-0094](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0094-client-sensor-and-actuator-are-profiles-of-one-spoke.md) §9 (bounded in size and age, destroyed continuously, never authoritative, not released until promoted). The capture-spoke rules of §§7–8 are left to a future capture page.
- Detection, not interpretation: [ADR-0094](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0094-client-sensor-and-actuator-are-profiles-of-one-spoke.md) §6 ("Detection is what rings the doorbell; distillation is the hub's"). Today's spokes send what the user typed or said unchanged.
- Release and trust: [ADR-0094](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0094-client-sensor-and-actuator-are-profiles-of-one-spoke.md) §3 (release gate) and §5 (the hub decides the band; a per-spoke ceiling refuses what exceeds it). Neither a released set nor a band ceiling exists in the code at this revision; ADR-0094 itself records that "the band is assigned by the door today", so an admitted caller's input is stamped as the user's own word. The bands are asserted, derived and attested (`BeliefBand`, ADR-0072).

</details>
