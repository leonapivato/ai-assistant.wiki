[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Sensors](https://github.com/leonapivato/ai-assistant/wiki/Sensors) → **External sensors**

**What runs outside the hub to sense the world?**

An **external sensor** runs outside the hub, in a **spoke**. Its input takes three steps: the spoke **connects**, the sensor **sends**, and the hub decides how far to **trust** it. Every external sensor today is a way for you to talk to the assistant.

```mermaid
flowchart LR
    subgraph SP["Spoke"]
        S["External sensor"]
    end
    S -- "1 · connect" --> C(["Channel"])
    C -- "2 · send" --> H["Hub<br/>3 · trust"]
    style H fill:#dbeafe,stroke:#2563eb,color:#172554
    style C fill:#fdf2f8,stroke:#db2777,color:#831843
```

## Connect

- **The spoke opens the connection.** The hub never connects to a spoke; anything the hub sends a spoke travels over a connection the spoke opened.
- **The spoke is admitted first.** On the hub's machine a spoke connects through a local socket. From another machine it needs two facts, neither enough alone: it is at the network identity you enrolled at the hub, and it presents the credential that enrolment created.
- **Admission can be withdrawn.** Revoking a device at the hub stops it being admitted and closes the connections it holds.

## Send

An external sensor reaches the hub in one of three ways:

| | Who starts it | What it carries | Built |
| --- | --- | --- | --- |
| **[Push](https://github.com/leonapivato/ai-assistant/wiki/Push)** | The spoke | The input, on a [channel](https://github.com/leonapivato/ai-assistant/wiki/Channels) | Yes |
| **Doorbell** | The spoke | Nothing: only that something is waiting, not even when it happened | No |
| **Pull** | The hub, over a connection the spoke opened | Only what the spoke has released | No |

- **It sends only what it has released.** Nothing leaves the edge that the spoke has not chosen to send. *Not built:* no spoke keeps a released set yet.
- **It detects; it does not interpret.** A spoke may decide whether to send, by detecting speech, a wake word or a threshold. It may not decide what the input means: no summarizing, classifying or extracting facts. That is the hub's work, which is why speech is sent as audio.

## Trust

**The hub decides how far to trust an input, never the spoke.** Whether input counts as your own word or as a source's report is the hub's decision, from what it knows about the spoke; a spoke cannot claim a standing, and input above the spoke's ceiling is refused. *Not built:* today every admitted spoke carries you, so what it pushes counts as your word.

## Keep

**Nothing that matters stays at the edge.** A spoke may hold temporary state, such as a rolling capture buffer, bounded in size and age and discarded continuously. That state is never authoritative: the hub never depends on it, and none of it counts as sent until the spoke releases it. Today's spokes hold almost nothing; the gateway keeps only a browser session.

## External sensors today

| Spoke | What it senses | Channel |
| --- | --- | --- |
| **Command line** | What you type | Conversation |
| **Browser**, through the gateway | What you type or say | Conversation |
| **Any admitted program** | An event it reports | Informational event (the hub accepts one; no shipped spoke sends one yet) |

The browser talks to the gateway, and the gateway is the spoke that connects to the hub.

## Explore deeper

| Page | What you'll understand |
| --- | --- |
| [Push](https://github.com/leonapivato/ai-assistant/wiki/Push) | What a push carries, and what comes back. |

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels) | The path an external sensor pushes on. |
| [Activations](https://github.com/leonapivato/ai-assistant/wiki/Activations) | What happens when pushed input arrives, and whose input carries authority. |
| [Internal sensors](https://github.com/leonapivato/ai-assistant/wiki/Internal-sensors) | The sensors that run inside the hub. |

<details>
<summary>Sources and verification</summary>

Checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-23.

- Spokes today: [command line](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/interfaces/cli.py) (text) and the [browser gateway](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/interfaces/gateway/server.py) (text and speech). Informational events: [ADR-0274](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0274-channel-input-and-reply-contract.md) §2 and §7, reachable by any admitted caller over the local API.
- Spokes: [ADR-0094](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0094-client-sensor-and-actuator-are-profiles-of-one-spoke.md) §2 ("Every connection between the hub and a spoke is established by the spoke"); admission by [ADR-0124](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0124-the-hop-is-a-third-egress-boundary-and-a-device-is-admitted-by-two-facts.md) (two independent facts; the overlay network, Tailscale first) and the [remote hub guide](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/guide/remote-hub.md). No standalone sensor or actuator spoke exists.
- Push, doorbell and pull: [ADR-0094](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0094-client-sensor-and-actuator-are-profiles-of-one-spoke.md) §1 (the three capabilities), §2 (pull rides a connection the spoke opened), §4 (a doorbell carries no content and makes no claim about when its source spoke). Doorbell and pull are not built.
- Revocation: `ai-assistant-device revoke` in the [remote hub guide](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/guide/remote-hub.md) ("stops the hub admitting that device and closes the connections it currently holds").
- Temporary edge state: [ADR-0094](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0094-client-sensor-and-actuator-are-profiles-of-one-spoke.md) §9 (bounded in size and age, destroyed continuously, never authoritative, not released until promoted). The capture-spoke rules of §§7–8 are left to a future capture page.
- Detection, not interpretation: [ADR-0094](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0094-client-sensor-and-actuator-are-profiles-of-one-spoke.md) §6 ("Detection is what rings the doorbell; distillation is the hub's"). Today's spokes send what you typed or said unchanged.
- Release and trust: [ADR-0094](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0094-client-sensor-and-actuator-are-profiles-of-one-spoke.md) §3 (release gate) and §5 (the hub decides the band; a per-spoke ceiling refuses what exceeds it). Neither a released set nor a band ceiling exists in the code at this revision; ADR-0094 itself records that "the band is assigned by the door today", so an admitted caller's input is stamped as the user's own word. The bands are asserted, derived and attested (`BeliefBand`, ADR-0072).

</details>
