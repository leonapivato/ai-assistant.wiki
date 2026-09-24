[Home](https://github.com/leonapivato/ai-assistant/wiki) → **Sensors**

**What brings the world into the assistant?**

A **sensor** brings input from the world into the hub. An **internal sensor** runs inside the hub, which **pulls** from it directly. An **external sensor** runs outside the hub, in a spoke, and reaches the hub over a **channel**: it can **push** its input, ring a **doorbell** to say something is waiting, or be **pulled** by the hub. Only push is built today.

```mermaid
flowchart LR
    EX["External sensor<br/>in a spoke"]
    CH(["Channel"])
    subgraph HUB["The hub"]
        H["Hub"]
        IN["Internal sensor"]
    end
    EX -- "push" --> CH
    EX -. "doorbell · not built" .-> CH
    EX -. "pull · not built" .-> CH
    CH --> H
    IN -- "pull" --> H
    style HUB fill:#eff6ff,stroke:#2563eb,color:#172554
    style CH fill:#fdf2f8,stroke:#db2777,color:#831843
    linkStyle 0 stroke:#db2777,stroke-width:2px
    linkStyle 1,2 stroke:#9ca3af,stroke-width:1.5px
    linkStyle 4 stroke:#2563eb,stroke-width:2px
```

The hub never opens a connection to a spoke. A doorbell or a pull would travel over a connection the spoke opened, and a pull could return only what the spoke has chosen to release.

## Key terms

| Term | Meaning |
| --- | --- |
| **Channel** | The path between an external sensor and the hub, owned by neither. The spoke opens the connection it rides on and names the channel; the hub resolves it. A channel may carry a reply back. There are two kinds today: a conversation, which carries replies, and an informational event, which is input only. |
| **Activation** | One pushed input waking the assistant. When the hub finishes processing it, an episode records it (see [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub)). |

## Push activates, pull does not

**Every pushed input is an activation; a pull never is.** The hub decides when to pull, on its own schedule or during an activation, so a pull cannot start one.

## Authority

**Only you carry authority.** Your own input directs the assistant and answers its approval questions. A channel's identity carries none. Everything else the hub senses is outside content: it can inform a plan but not authorize one, so an action planned over it asks you first and a belief drawn from it waits for your confirmation. An informational event leads to no action at all. [Outside-content lineage](https://github.com/leonapivato/ai-assistant/wiki/Outside-content-lineage) has the details and the one exception, web search.

## Example

Overnight, the hub reads your calendar on its schedule. Nothing activates the assistant. In the morning, a delivery service pushes "your package has arrived" as an informational event. That is an activation: the hub summarizes the event, sends no reply and takes no action.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Actuators](https://github.com/leonapivato/ai-assistant/wiki/Actuators) | How decisions leave the hub. |
| [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) | How a plan's request for evidence is served. |
| [Outside-content lineage](https://github.com/leonapivato/ai-assistant/wiki/Outside-content-lineage) | How outside content is tracked, and where it makes an action ask. |

<details>
<summary>Sources and verification</summary>

Checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-23.

- Channels: [ADR-0274](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0274-channel-input-and-reply-contract.md) §2 (identity is a type and an instance; `conversation` and `informational_event` are the two supported types; identity conveys no authority) and §7 (informational processing: one transient summary, no reply). The hub accepts informational events over the local API; no shipped spoke sends one, so the example's delivery service is illustrative.
- Activations and episodes: [ADR-0275](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0275-an-episode-records-one-activation-after-processing-ends.md) and [ADR-0276](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0276-an-activation-is-understood-before-it-is-associated-and-the-understanding-is-retained-with-its-episode.md).
- Scheduled pulls: the calendar and email readers run as jobs in [the scheduler](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/service/scheduler.py) and propose what they read to memory ([calendar](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/readers/calendar.py), [email](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/readers/email.py)).
- Pulls during an activation: a plan's read kinds, including local files and web search, served as on [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing); [files](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/readers/files.py), [web search](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/tools/web_search.py), [forecast](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/tools/forecast.py) (a reference provider, ADR-0260 §12). Web search and the forecast are filed under `tools/` in the code but only read.
- Push, doorbell and pull: [ADR-0094](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0094-client-sensor-and-actuator-are-profiles-of-one-spoke.md) §1 names the three capabilities, §2 rules that the spoke always opens the connection and a pull rides it, §3 that a pull returns only released content, §4 that a doorbell carries no content. Doorbell and pull are ratified but not built ("Pull has no instance today"): the wire protocol is serial and spoke-initiated, so a hub-initiated request is not expressible, and how pull rides the connection is left to a later ADR. How long a spoke's connection stays open is not decided.

</details>
