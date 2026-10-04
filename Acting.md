[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → **Acting**

## How are authorized actions carried out?

**Acting** is the phase that runs the actions [authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) allowed: reads, acts in the world, setting timers and watches, and delivering a reply or a question. It calls no model. For each action it records what happened, **done**, **not done** or **unknown**, and hands the results back so the [controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) can decide what is due next. Like a human who writes down that they posted the letter the moment they post it, it records effects as they happen, not at the end of the day.

```mermaid
flowchart LR
    Z["Authorized actions"] --> X["Acting<br/>no model"]
    X -->|"structured read results,<br/>effects while steps are left"| P["Planning"]
    X -->|"unstructured read results"| D["Digesting"]
    X -->|"effects when the plan is done"| C["Closing"]
    X -->|"effects, as they happen"| S["The story"]
    click Z "https://github.com/leonapivato/ai-assistant/wiki/Authorizing"
    click P "https://github.com/leonapivato/ai-assistant/wiki/Planning"
    click S "https://github.com/leonapivato/ai-assistant/wiki/Stories"
    click D "https://github.com/leonapivato/ai-assistant/wiki/Digesting"
    click C "https://github.com/leonapivato/ai-assistant/wiki/Closing"
    classDef unbuilt stroke-dasharray: 5 5
    class D,C,S unbuilt
```

## What it runs

| Action | What comes back |
| --- | --- |
| **A read** | Its result, or why there is none. Structured results go back to planning; unstructured ones, such as a web page, go to digesting first. |
| **An act in the world** | Its effect: done, not done or unknown. |
| **A timer or watch** | Nothing that makes closing due; it is an action inside the assistant. |
| **A reply or question** | Delivered on a channel that reaches the user. |

## Rules

- **Effects are durable as they happen.** An effect is written to the activation's story the moment it happens, not when the episode is recorded, and timers and watches are durable from the moment they are set.
- **An unknown outcome is never a failure.** Nothing repeats it or does the same thing another way until a read checks what happened or the user is asked.
- **A result is what the integration confirmed.** An accepted call proves only what the tool reports, and a reply never claims more than the record shows.
- **Locked on the thing acted on.** Concurrent actions on the same thing take a lock and recheck it, and authorizing rechecks the approval, after taking it.
- **Only output that leaves goes out on a channel.** A read, an act in the world and a reply leave through an [actuator](https://github.com/leonapivato/ai-assistant/wiki/Actuators) on a channel; an action inside the assistant, such as setting a timer or writing memory, runs directly on the hub's own records ([what crosses a channel](https://github.com/leonapivato/ai-assistant/wiki/Channels#what-crosses-a-channel)).
- **Nothing is stopped halfway.** An action already running finishes; cancelling it afterwards is a new action.

## Explore deeper

| Page | What you'll understand |
| --- | --- |
| [Tool selection](https://github.com/leonapivato/ai-assistant/wiki/Tool-selection) | How a named capability becomes one concrete tool call. |
| [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) | How reads run, what they may disclose, and the kinds of outcome they return. |

<details>
<summary>Sources and verification</summary>

Checked against [31c793a3](https://github.com/leonapivato/ai-assistant/commit/31c793a3) on 2026-09-27.

- Acting as a controller phase, reads as actions, the done / not done / unknown record, routing of results to planning, digesting or closing, durable effects, timers and watches, the lock and recheck, and not stopping an action halfway: **Direction, not ratified** (owner, 2026-09-26 and 2026-09-27; [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller)). Which results count as structured, and delivery as an action (against [ADR-0170](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0170-a-reply-is-not-a-tool-the-turn-composes-its-answer-and-the-outcome-carries-it.md)'s "a reply is not a tool"), are open on [#2593](https://github.com/leonapivato/ai-assistant/issues/2593); write-ahead durability on [#2584](https://github.com/leonapivato/ai-assistant/issues/2584).
- Only output that leaves going out on a channel, and actions inside the assistant running directly: **Direction, not ratified** (owner, 2026-10-04), checked against [71a4ac3c](https://github.com/leonapivato/ai-assistant/commit/71a4ac3c) on 2026-10-04.
- What is built: the step runner selects, permits, executes and assesses each step of a plan ([`runner.py`](https://github.com/leonapivato/ai-assistant/blob/31c793a3/src/ai_assistant/orchestration/runner.py)); a claim is recorded before a call is invoked; an indeterminate outcome is recorded as such ([ADR-0192](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0192-an-authorisation-is-spent-by-the-act-it-authorises-and-the-trail-gains-an-invocation-row.md)); the reply may not claim more than the record ([ADR-0170](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0170-a-reply-is-not-a-tool-the-turn-composes-its-answer-and-the-outcome-carries-it.md)). The earlier Execution page described that runner and remains in the wiki's Git history.

</details>
