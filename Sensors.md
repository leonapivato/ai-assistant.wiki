[Home](https://github.com/leonapivato/ai-assistant/wiki) → **Sensors**

**What brings the world into the assistant?**

A **sensor** brings something from the world into the hub. Most sensors run inside the hub. A **spoke** is a separate program that connects to the hub from the edge; today every spoke carries a conversation, so what you say is the one sense that arrives from the edge.

## Sensors today

| Sensor | What it brings in |
| --- | --- |
| **A conversation** | What you say, through the command line, the browser, or voice. |
| **Calendar, email and files** | Your events, message envelopes and file contents, from sources you configure. |
| **Web search** | Results from the configured search provider. |
| **Weather forecast** | A forecast for a place and time. |

Some sensors run on a schedule between conversations (the calendar, for example); others run when a plan asks for evidence (see [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing)).

## Authority

**A conversation is the only sensor that carries authority.** What you say directs the assistant and answers its approval questions. Everything else it senses is outside content: it can inform a plan but not authorize one, so an action planned over it asks you first and a belief drawn from it waits for your confirmation. [Outside-content lineage](https://github.com/leonapivato/ai-assistant/wiki/Outside-content-lineage) has the details and the one exception, web search.

## Example

You ask what's on tomorrow. The hub already has your calendar, read on its schedule, and answers from it. You then ask for the weather at your first meeting; the plan asks for a forecast, and the answer uses it. Neither the calendar nor the forecast could have told the assistant to do anything; only your questions did.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Actuators](https://github.com/leonapivato/ai-assistant/wiki/Actuators) | The other half: how decisions leave the hub. |
| [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) | How a plan's request for evidence is served. |
| [Outside-content lineage](https://github.com/leonapivato/ai-assistant/wiki/Outside-content-lineage) | How content from outside is tracked and where it makes an action ask. |

<details>
<summary>Sources and verification</summary>

Checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-23.

- Readers: [calendar](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/readers/calendar.py) (one local `.ics` file), [email](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/readers/email.py) (one local mbox, envelopes only) and [files](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/readers/files.py) (one configured directory, off until configured). The calendar reader runs as a scheduled job in [the scheduler](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/service/scheduler.py).
- Web search and the forecast are filed under `tools/` in the code ([web search](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/tools/web_search.py), [forecast](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/tools/forecast.py)); they only read, so this page counts them as sensors. The forecast is a reference provider (ADR-0260 §12).
- Spokes: [ADR-0094](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0094-client-sensor-and-actuator-are-profiles-of-one-spoke.md) names client, sensor and actuator as capability profiles of a spoke, not types. The spokes at this revision are the command line, the browser gateway and voice; ADR-0094 calls each a **client**, which this wiki reads as a conversation sensor plus a conversation actuator. No standalone sensor spoke exists.
- Authority: outside-content lineage and belief confirmation, as described on the Outside-content lineage page.

</details>
