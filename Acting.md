[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → **Acting**

## How are authorized actions carried out?

**Acting** is the phase that runs the actions [authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) allowed: reads, acts in the world, actions on the assistant's own records such as setting timers and watches, and writing messages into a place. It calls no model. For each action it records what happened, **done**, **not done** or **unknown**, and hands the results back so the [controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) can decide what is due next. Like a human who writes down that they posted the letter the moment they post it, it records effects as they happen, not at the end of the day.

```mermaid
flowchart LR
    Z["Authorized actions"] --> X["Acting<br/>no model"]
    X -->|"structured read results,<br/>effects"| P["Planning"]
    X -->|"results carrying outside text"| D["Digesting"]
    X -->|"effects, as they happen"| S["The activation<br/>that made them"]
    click Z "https://github.com/leonapivato/ai-assistant/wiki/Authorizing"
    click P "https://github.com/leonapivato/ai-assistant/wiki/Planning"
    click S "https://github.com/leonapivato/ai-assistant/wiki/Activations"
    click D "https://github.com/leonapivato/ai-assistant/wiki/Digesting"
    classDef unbuilt stroke-dasharray: 5 5
    class D,S unbuilt
```

## What each capability declares

Acting runs calls, and what a call does is declared by its capability, set by the hub and never taken on trust from a tool. Every capability declares every property, and the hub offers planning no capability until it has, so a newly connected tool is usable only once declared.

| Property | Values | What it decides |
| --- | --- | --- |
| **Effect** | None, the assistant's own records, or the world | Effects in the world are claimed before they run, and their outcome can be unknown |
| **Leaves the hub** | Yes or no | Whether the call goes out through an [actuator](https://github.com/leonapivato/ai-assistant/wiki/Actuators) on a channel, or runs directly on the hub's own records |
| **Result** | None, no outside text, or may carry outside text | A result that may carry outside text takes what the call is looking for; when it arrives, the text someone other than the user or the assistant wrote goes to [digesting](https://github.com/leonapivato/ai-assistant/wiki/Digesting) first, record by record, and the rest goes back to planning |
| **Outcome can be unknown** | Yes or no | An unknown outcome is never repeated or done another way |
| **Safe to repeat** | Yes or no | Whether the same call may run twice in one matter |

A message is the round's text, written by the place's writer into the place planning chose. It counts as sent once the place has recorded it, and a message cut off before it finished is recorded as cut off. Its record names the activation that wrote it, so the [place window](https://github.com/leonapivato/ai-assistant/wiki/Place-window) links it to that activation.

## Rules

- **Effects are durable as they happen.** An effect is written the moment it happens, pointing at the activation that made it, not when the episode is recorded, and timers and watches are durable from the moment they are set.
- **An unknown outcome is never a failure.** Nothing repeats it or does the same thing another way until a read checks what happened or the user is asked, and the duplicate check counts it as done.
- **A result is what the integration confirmed.** An accepted call proves only what the tool reports, and a reply never claims more than the record shows.
- **Locked on the thing acted on.** Concurrent actions on the same thing take a lock and recheck it, and authorizing rechecks the approval, after taking it.
- **Only output that leaves goes out on a channel.** A read, an act in the world and a reply leave through an [actuator](https://github.com/leonapivato/ai-assistant/wiki/Actuators) on a channel; an action inside the assistant, such as setting a timer or writing memory, runs directly on the hub's own records ([what crosses a channel](https://github.com/leonapivato/ai-assistant/wiki/Channels#what-crosses-a-channel)).
- **Nothing is done twice by mistake.** A call with the same capability and values as an effect of the episodes in the activation's stories, where the capability is not safe to repeat, is refused as already done, unless planning marks it a deliberate repeat.
- **Nothing is stopped halfway.** An action already running finishes; cancelling it afterwards is a new action.
- **A stop starts nothing new.** Once an activation is stopped, no further action is claimed and no new message is written; an action already claimed finishes and records its outcome.

## Explore deeper

| Page | What you'll understand |
| --- | --- |
| [Tool selection](https://github.com/leonapivato/ai-assistant/wiki/Tool-selection) | How a named capability becomes one concrete tool call. |
| [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) | How reads run, what they may disclose, and the kinds of outcome they return. |

<details>
<summary>Sources and verification</summary>

Checked against [31c793a3](https://github.com/leonapivato/ai-assistant/commit/31c793a3) on 2026-09-27; the 2026-10-05 changes against [8fe54b36](https://github.com/leonapivato/ai-assistant/commit/8fe54b36).

- Acting as a controller phase, reads as actions, the done / not done / unknown record, routing of results to planning or digesting, durable effects, timers and watches, the lock and recheck, and not stopping an action halfway: **Direction, not ratified** (owner, 2026-09-26 and 2026-09-27; [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller)). Which results count as structured, and delivery as an action (against [ADR-0170](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0170-a-reply-is-not-a-tool-the-turn-composes-its-answer-and-the-outcome-carries-it.md)'s "a reply is not a tool"), are open on [#2593](https://github.com/leonapivato/ai-assistant/issues/2593); write-ahead durability on [#2584](https://github.com/leonapivato/ai-assistant/issues/2584).
- Only output that leaves going out on a channel, and actions inside the assistant running directly: **Direction, not ratified** (owner, 2026-10-04), checked against [71a4ac3c](https://github.com/leonapivato/ai-assistant/commit/71a4ac3c) on 2026-10-04.
- Every capability declaring every property before planning is offered it; the result property as who wrote the text (none, no outside text, may carry outside text), digested record by record; effects pointing at the activation; the duplicate refusal scoped by the stories' episodes: **Direction, not ratified** (owner, 2026-10-08).
- **Direction, not ratified** (owner, 2026-10-11, the passes over the ADRs [#2723](https://github.com/leonapivato/ai-assistant/pull/2723) converts into): the five properties are required fields of a tool's declaration beside what it declares today (risk, reversibility, data tiers, cost, retry guarantee), and "safe to repeat" is not the retry guarantee; the hub adds a *looking for* argument and a deliberate-repeat mark where the rules need them; calls in the world and messages are claimed; effect records are kept for calls in the world, messages and calls not safe to repeat; an unknown outcome counts as done for the duplicate check; remembering is not safe to repeat.
- Capabilities declaring effect, whether they leave the hub, their result, whether an outcome can be unknown and whether they are safe to repeat, with the most dangerous value by default and outside tools' own annotations taken as hints only; the duplicate refusal, scoped to the matter, reusing ADR-0259 and ADR-0265's effect key: **Direction, not ratified** (owner, 2026-10-07).
- Effects returning to planning, whose last round writes the report, where a closing phase was: **Direction, not ratified** (owner, 2026-10-05, the phases' pass 0).
- **Ratified**, [ADR-0293](https://github.com/leonapivato/ai-assistant/blob/8fe54b36/docs/adr/0293-the-hubs-chat-is-a-hosted-medium-and-a-conversation-keeps-its-own-transcript.md) §6: the writer writes the assistant's messages into a conversation, a message is sent once recorded, an activation may write several, a cut-off message is recorded as cut off, and a stopped activation writes no new message; **Built** for the chat's composed reply (§10, `orchestration/chat.py`). [ADR-0297](https://github.com/leonapivato/ai-assistant/blob/8fe54b36/docs/adr/0297-a-stop-is-marked-on-the-activation-and-recorded-where-claims-are-decided.md) §2, §4: no claim lands once a stop is recorded, and work already entered finishes and records what it owes: **Built**.
- What is built: the step runner selects, permits, executes and assesses each step of a plan ([`runner.py`](https://github.com/leonapivato/ai-assistant/blob/31c793a3/src/ai_assistant/orchestration/runner.py)); a claim is recorded before a call is invoked; an indeterminate outcome is recorded as such ([ADR-0192](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0192-an-authorisation-is-spent-by-the-act-it-authorises-and-the-trail-gains-an-invocation-row.md)); the reply may not claim more than the record ([ADR-0170](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0170-a-reply-is-not-a-tool-the-turn-composes-its-answer-and-the-outcome-carries-it.md)). The earlier Execution page described that runner and remains in the wiki's Git history.

</details>
