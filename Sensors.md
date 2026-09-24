[Home](https://github.com/leonapivato/ai-assistant/wiki) → **Sensors**

**What brings the world into the assistant?**

A **sensor** brings input from the world into the hub. An **external sensor** runs outside the hub, in a spoke, and **pushes** its input over a channel. An **internal sensor** runs inside the hub, which **pulls** input through it.

```mermaid
flowchart LR
    subgraph OUT["Outside the hub"]
        subgraph EXT["External sensors, in spokes"]
            K["What you type or say<br/>command line, browser, voice"]
            E["An event source"]
        end
        C["Your calendar,<br/>email and files"]
        WB["The web and a<br/>forecast provider"]
    end
    subgraph HUB["The hub"]
        CH["Channels"]
        subgraph INT["Internal sensors"]
            R["Calendar, email<br/>and file readers"]
            S["Web search<br/>and forecast"]
        end
    end
    K -- "pushed" --> CH
    E -- "pushed" --> CH
    C -. "pulled" .-> R
    WB -. "pulled" .-> S
    style HUB fill:#eff6ff,stroke:#2563eb,color:#172554
    linkStyle 0,1 stroke:#db2777,stroke-width:2px
    linkStyle 2,3 stroke:#2563eb,stroke-width:2px
```

External sensors always push because a spoke always opens its own connection to the hub. Pulls do not use channels: an internal sensor reads its source directly.

## Key terms

| Term | Meaning |
| --- | --- |
| **Channel** | The medium an external sensor pushes its input on. It identifies where the input came from, and may carry a reply back. There are two kinds today: a conversation, which carries replies, and an informational event, which is input only. |
| **Activation** | One pushed input waking the assistant. When the hub finishes processing it, an episode records it (see [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub)). |

## Push activates, pull does not

**Every pushed input is an activation; a pull never is.** The hub pulls either on its own schedule, as with your calendar and email, or during an activation when a plan needs evidence, as with files, web search and the forecast. When to pull is the hub's decision, not the sensor's.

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
- Spokes open the connection: [ADR-0094](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0094-client-sensor-and-actuator-are-profiles-of-one-spoke.md). No standalone sensor spoke exists.

</details>
