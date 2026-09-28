[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → **Closing**

## What does closing do?

**Closing** is the phase that runs when a plan's actions in the world are done. It asks whether they worked and writes the **report**: what happened, checked against the evidence, so nothing is reported as done beyond what the evidence shows. The report is delivered like any reply, through [authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) and [acting](https://github.com/leonapivato/ai-assistant/wiki/Acting).

```mermaid
flowchart LR
    X["Acting<br/>effects, plan done"] --> C["Closing<br/>one call"]
    C -->|"a report checked<br/>against the evidence"| Z["Authorizing"]
    Z --> Y["Acting<br/>delivers it"]
    click X "https://github.com/leonapivato/ai-assistant/wiki/Acting"
    click Z "https://github.com/leonapivato/ai-assistant/wiki/Authorizing"
    click Y "https://github.com/leonapivato/ai-assistant/wiki/Acting"
    classDef unbuilt stroke-dasharray: 5 5
    class C unbuilt
```

## Rules

- **Only effects in the world make it due.** Setting a timer or watch, writing memory and linking a story are actions inside the assistant and never make closing due.
- **Nothing is reported beyond the evidence.** An effect whose outcome is unknown is reported as unknown.
- **It waits for recall.** Closing never starts while a [recall hook](https://github.com/leonapivato/ai-assistant/wiki/Recall#the-recall-hook) run is pending.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Acting](https://github.com/leonapivato/ai-assistant/wiki/Acting) | How effects are recorded as done, not done or unknown. |
| [Episodes](https://github.com/leonapivato/ai-assistant/wiki/Episodes) | How the activation's record is written once processing ends. |

<details>
<summary>Sources and verification</summary>

Checked against [851200b5](https://github.com/leonapivato/ai-assistant/commit/851200b5) on 2026-09-28.

- Closing as a phase, due when the plan is done after effects in the world, its report checked against the evidence, delivered as output, and waiting for recall: **Direction, not ratified** (owner, 2026-09-26 and 2026-09-27). Its details are left to the phase's design ([#2593](https://github.com/leonapivato/ai-assistant/issues/2593)); endings on [#2588](https://github.com/leonapivato/ai-assistant/issues/2588).
- Nothing like it is built: today the turn composes its answer after the step runner ([ADR-0170](https://github.com/leonapivato/ai-assistant/blob/851200b5/docs/adr/0170-a-reply-is-not-a-tool-the-turn-composes-its-answer-and-the-outcome-carries-it.md)).

</details>
