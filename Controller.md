[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → **Controller**

## What is the controller?

Handling an [activation](https://github.com/leonapivato/ai-assistant/wiki/Activations) takes several separate jobs, each done by a **phase**: recalling what is relevant, understanding it, planning, authorizing, acting, digesting what comes back and closing. The **controller** is the part of the hub that decides which phase runs next and when processing is done, much like the part of a human mind that decides what to attend to next. It keeps asking one question: given everything the activation's [episode](https://github.com/leonapivato/ai-assistant/wiki/Episodes) records so far, what is due next? When a phase is due, the controller runs it; the phase adds what it found to the episode and hands back. When nothing is due, processing ends and the channel the activation arrived on gets what it is owed.

The controller does none of the work and never calls a model. Every choice is a fixed rule that reads what the phases produced, so its behaviour is predictable, each choice can be explained, and nothing inside an activation can steer it. The phases do the thinking and the doing; the controller decides what comes next and makes sure processing stops.

```mermaid
flowchart LR
    IN["Activation<br/>arrives on a channel"] --> C{"Controller<br/>is a phase due?"}
    C -->|"yes: run it"| P["Phase"]
    P -->|"adds its result"| E["Episode"]
    E -->|"read by the rules"| C
    C -->|"nothing is due"| X["Processing ends<br/>the channel gets what it is owed"]
    click IN "https://github.com/leonapivato/ai-assistant/wiki/Activations"
    click E "https://github.com/leonapivato/ai-assistant/wiki/Episodes"
```

## How it chooses

| Principle | What it means |
| --- | --- |
| **Models propose, rules decide** | Where a choice needs judgment, a phase makes that judgment and the rule reads its outcome. |
| **Readiness, not a script** | The controller runs whatever is due, so it can skip a phase with nothing to do, run one again, or go back when a later phase learns something that changes an earlier result. |
| **Rules read results, not history** | A rule asks whether what a phase would produce is missing, not whether the phase has run, so a later rule that makes a phase due again changes nothing else. |
| **A fixed default on failure** | A phase that fails or runs out of time has a fixed default, such as ending processing, so a broken model call never leaves the controller to guess. |
| **Every choice is recorded** | The episode keeps each phase the controller ran, the rule that made it due and how it ended, closed by the rule that ended processing. |

## What makes a phase due

| When the episode gains | What becomes due |
| --- | --- |
| A newly arrived activation | [Recall](https://github.com/leonapivato/ai-assistant/wiki/Recall) |
| Input that nothing understands yet | [Understanding](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) |
| A new understanding version | [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) starts over |
| A plan with an action to take | [Authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing), then [acting](https://github.com/leonapivato/ai-assistant/wiki/Acting) |
| Read results or evidence | The next planning round |
| Effects of actions in the world, while the plan has steps left | The next planning round |
| Effects of actions in the world, when the plan is done | [Closing](https://github.com/leonapivato/ai-assistant/wiki/Closing) |
| A contest from the [recall hook](https://github.com/leonapivato/ai-assistant/wiki/Recall#the-recall-hook) | Understanding runs again |

Two rules hold a phase back:

- **Planning and closing wait for the recall hook.** They never start while a hook run is pending, so nothing can appear during planning that the plan missed.
- **Outside content can skip planning.** When the input is outside content, such as an email, and understanding links it to no [story](https://github.com/leonapivato/ai-assistant/wiki/Stories) and finds nothing that needs the user, planning is not due.

## What it owes the channel

The controller reads two things each [channel](https://github.com/leonapivato/ai-assistant/wiki/Channels) declares:

| What a channel declares | What the controller does with it |
| --- | --- |
| What a finished activation owes it | Makes sure it is delivered: a text chat is owed a reply; an inbox is owed nothing, though the user may be notified; a timer is owed what its story's plan calls for |
| Who may perceive its output | Holds everything sent there to it, so nothing private goes out where others may perceive it |

## How processing ends

| Guard | What it does |
| --- | --- |
| **Phase limit** | Processing always ends: there is a limit on phases, and processing ends when no progress is made. |
| **Start deadline** | After it, no new action begins. |
| **Finish deadline** | Comes later, leaving room for running actions, closing and the reply. |
| **Fixed message** | An owed reply is never dropped: when processing cannot finish on a channel that is owed a reply, the controller delivers a fixed message without a model call, listing any effects that did happen. |

## Example

The user asks to book Riverside for Saturday if the weekend is dry.

| Step | Why it is due |
| --- | --- |
| 1. Recall | The activation has just arrived. |
| 2. Understanding | Nothing understands the input yet. |
| 3. Planning | Understanding has recorded a version and no recall hook run is pending. The plan asks the user to confirm the site and price. |
| 4. Authorizing, then acting | The plan has an action to take: delivering the question. |
| End | Nothing is due, so processing ends. |

When the user's yes arrives, it is a new activation, and the same rules take it through again.

## Explore deeper

**The phases**

| Page | What you'll understand |
| --- | --- |
| [Recall](https://github.com/leonapivato/ai-assistant/wiki/Recall) | How long-term memories are brought to hand, and how the recall hook keeps them current. |
| [Understanding an activation](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) | How the hub works out what an activation is. |
| [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) | How the assistant decides what to do, in rounds. |
| [Authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) | Who grants authority, and how each action is checked before it runs. |
| [Acting](https://github.com/leonapivato/ai-assistant/wiki/Acting) | How authorized actions run, and how their results are recorded. |
| [Digesting](https://github.com/leonapivato/ai-assistant/wiki/Digesting) | How outside content a read brought back becomes evidence. |
| [Closing](https://github.com/leonapivato/ai-assistant/wiki/Closing) | How the report is checked against the evidence. |

**Around the phases**

| Page | What you'll understand |
| --- | --- |
| [Episodes](https://github.com/leonapivato/ai-assistant/wiki/Episodes) | The record of one activation that the phases add to. |
| [Stories](https://github.com/leonapivato/ai-assistant/wiki/Stories) | How episodes that belong together are linked across activations. |
| [Model calls](https://github.com/leonapivato/ai-assistant/wiki/Model-calls) | What a model call may read, what it cites, and how many are made. |
| [Concurrent activations](https://github.com/leonapivato/ai-assistant/wiki/Concurrent-activations) | What happens when two activations overlap. |
| [Riverside example](https://github.com/leonapivato/ai-assistant/wiki/Riverside-example) | One situation followed across the phases. |

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Activations](https://github.com/leonapivato/ai-assistant/wiki/Activations) | What an activation is made of. |
| [Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels) | The media activations arrive on and output leaves by, and what each declares. |

<details>
<summary>Sources and verification</summary>

Checked against [851200b5](https://github.com/leonapivato/ai-assistant/commit/851200b5) on 2026-09-28.

- The controller as the chooser, readiness, the recall wait, rules over results, fixed defaults, the record, what it reads from channels, the deadlines and how processing ends: **Direction, not ratified** (owner, 2026-09-26 to 2026-09-28, refined through three rounds of scenario stress tests). The controller is the chooser only (owner, 2026-09-28); the phases, authority, concurrency and model calls each have their own page.
- What is built: the controller's skeleton. `ActivationController` ([`controller.py`](https://github.com/leonapivato/ai-assistant/blob/851200b5/src/ai_assistant/orchestration/controller.py)) runs every channel activation's existing stages by ordered rules over decisions, never over whether a stage has run, with a separate once-per-pass guard; it calls no model, ends a pass on a failed or timed-out stage by a fixed default, and records each stage it ran, the rule that made it due and how it ended with the episode: **Built**, [ADR-0280](https://github.com/leonapivato/ai-assistant/blob/851200b5/docs/adr/0280-an-activation-controller-runs-the-stages-by-rules-and-records-every-choice-with-the-episode.md) (M38). Its stages are today's (routing, understanding, goal association, the turn loop, driving a step, composing, the event summary), not yet the phases; a stage is the code's unit and does not map one to one onto a phase. `resume` of parked work keeps its own path. Recall as the first stage is proposed in ADR-0281 ([#2594](https://github.com/leonapivato/ai-assistant/pull/2594), M39).
- The direction would supersede, once ratified: [ADR-0249](https://github.com/leonapivato/ai-assistant/blob/851200b5/docs/adr/0249-the-goal-carries-its-interpretation-the-attempt-carries-the-phase-and-the-planner-returns-its-understanding.md) §6's rule that an attempt's phase "advances in that order and never moves backwards"; ADR-0276 §1's exclusion of long-term memory from understanding; [ADR-0274](https://github.com/leonapivato/ai-assistant/blob/851200b5/docs/adr/0274-channel-input-and-reply-contract.md) §7's informational-event processing, since events become activations like any other; routing of memory commands before understanding (ADR-0276 §5), which become understanding, planning and tool calls. Supersessions about authority are on Authorizing.
- What the direction relies on, as built: ADR-0249 §6's writer clause (orchestration stamps the phase and no model output writes it); [ADR-0275](https://github.com/leonapivato/ai-assistant/blob/851200b5/docs/adr/0275-an-episode-records-one-activation-after-processing-ends.md) §8 (an episode is recorded once processing ends and never changes); ADR-0276 §7 (a new understanding is added as a version); [ADR-0251](https://github.com/leonapivato/ai-assistant/blob/851200b5/docs/adr/0251-an-attempt-investigates-in-bounded-rounds-over-typed-read-outcomes-and-keeps-a-reserve-to-answer-with.md), the nearest built bound on rounds.
- Open: the numbers (deadlines, phase limit, no-progress rounds) on [#2589](https://github.com/leonapivato/ai-assistant/issues/2589); endings on [#2588](https://github.com/leonapivato/ai-assistant/issues/2588); the recall hook needing a stage that runs alongside the others on [#2591](https://github.com/leonapivato/ai-assistant/issues/2591).

</details>
