[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → **Planning**

## What does planning decide?

**Planning** is the phase that decides what the assistant should do for an activation. It reads what the activation has become so far, what the activation's [stories](https://github.com/leonapivato/ai-assistant/wiki/Stories) already hold, what the assistant is able to do and what the activation's [channel](https://github.com/leonapivato/ai-assistant/wiki/Channels) expects back, and it proposes a **plan**: the reads and acts to carry out, the timers and watches to set, and where to reply. When there is nothing to do in the world, the plan is the reply itself. Planning proposes and never permits; every action it names goes to [authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) first. It works in rounds, the way a human forms a plan, looks something up and plans again with what they found.

```mermaid
flowchart LR
    E["The episode<br/>understanding, recalled memories"] --> P["Planning"]
    S["The activation's stories<br/>earlier plans, questions, approvals"] --> P
    D["Digested evidence"] --> P
    C["Advertised capability names"] --> P
    CH["What the channel expects back"] --> P
    P -->|"a plan"| A["Authorizing"]
    A --> X["Acting"]
    X -->|"results, evidence, effects<br/>while the plan has steps left"| P
    click A "https://github.com/leonapivato/ai-assistant/wiki/Authorizing"
    click X "https://github.com/leonapivato/ai-assistant/wiki/Acting"
    click S "https://github.com/leonapivato/ai-assistant/wiki/Stories"
    click C "https://github.com/leonapivato/ai-assistant/wiki/Advertised-capability-names"
    click CH "https://github.com/leonapivato/ai-assistant/wiki/Channels"
    classDef unbuilt stroke-dasharray: 5 5
    class S,D,CH unbuilt
```

## What a plan holds

| Part | What it is |
| --- | --- |
| **Reads** | Information to fetch, such as a web search, a forecast or a file. Reads are actions like acts: authorized, then run by acting. |
| **Acts** | Actions in the world, such as a booking or a message sent. |
| **Timers and watches** | Notes to self that fire later, at a time or when something expected arrives, pointing at a story. |
| **The reply or question** | Where to reply, or the reply itself when nothing needs doing. A question to the user is delivered like any reply. What the channel expects says whether a reply is wanted; the user can ask for no reply to one message, but a failure or an unknown outcome is always reported. |

A plan is never edited. A changed plan is a new plan that says which one it replaces.

## Rounds

Planning runs again whenever the episode gains something the plan did not have:

| When the episode gains | Planning |
| --- | --- |
| A new understanding version | Starts over |
| Read results or evidence | Runs its next round |
| Effects of actions in the world, while the plan has steps left | Runs its next round |

Planning never starts while a [recall hook](https://github.com/leonapivato/ai-assistant/wiki/Recall#the-recall-hook) run is pending, so nothing appears during planning that the plan missed. A limit on rounds, and an end when no progress is made, keep it from running forever.

## Rules

- **It proposes; it never permits.** A plan grants nothing. Whether each action may run is authorizing's decision, by rule.
- **It never reads raw outside content.** It sees outside content only through [understanding's](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) and digesting's records, which keep the mark of where the content came from. It may ask a digest a specific question.
- **It takes up what the story holds.** When a story holds an earlier plan, planning takes it up, changes it or drops it, the way a human remembers what they meant to do and reconsiders it.
- **It asks about what it had to choose.** A direct instruction covers the values the user stated or that are obvious from context; anything material planning had to choose is asked about first. The approval question is generated from the parts and limits the plan shows (see [Authority](https://github.com/leonapivato/ai-assistant/wiki/Authorizing#authority)).
- **Asking what the user means and asking whether to act are different questions.** One settles the request; the other grants authority for an action.
- **It cites what it relies on,** by the labels the hub supplied.

## Explore deeper

| Page | What you'll understand |
| --- | --- |
| [Planner inputs](https://github.com/leonapivato/ai-assistant/wiki/Planner-inputs) | What the hub supplies to a planning call. |
| [Plan generation](https://github.com/leonapivato/ai-assistant/wiki/Plan-generation) | How one planning call turns its inputs into a structured plan. |
| [Read request](https://github.com/leonapivato/ai-assistant/wiki/Read-request) | The kinds of read a plan can name. |

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) | How each proposed action is checked before it runs. |
| [Acting](https://github.com/leonapivato/ai-assistant/wiki/Acting) | How the authorized actions run and what comes back. |

<details>
<summary>Sources and verification</summary>

Checked against [31c793a3](https://github.com/leonapivato/ai-assistant/commit/31c793a3) on 2026-09-27.

- Planning as a phase of the controller, its rounds, reads as actions, timers and watches in the plan, reading stories, never reading raw outside content, asking about material choices, and cites: **Direction, not ratified** (owner, 2026-09-26 and 2026-09-27; [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller)). Details the direction leaves to the phase's design, among them what exactly planning is given, the round limit, how plans encode steps that depend on each other, and when a clarification is material, are parked on [#2593](https://github.com/leonapivato/ai-assistant/issues/2593).
- Planning is told what the activation's channel expects back, such as a reply, and decides what to do; the user can waive an expected reply for one message, and failures are still reported: **Direction, not ratified** (owner, 2026-09-28). Today a turn's answer is composed after the step runner, not planned ([ADR-0170](https://github.com/leonapivato/ai-assistant/blob/851200b5/docs/adr/0170-a-reply-is-not-a-tool-the-turn-composes-its-answer-and-the-outcome-carries-it.md)).
- What is built: a planner-and-read loop in `LearningLoop` ([`loop.py`](https://github.com/leonapivato/ai-assistant/blob/31c793a3/src/ai_assistant/orchestration/loop.py)) with bounded rounds under [ADR-0251](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0251-an-attempt-investigates-in-bounded-rounds-over-typed-read-outcomes-and-keeps-a-reserve-to-answer-with.md), where a read request sits beside the plan's steps rather than among them ([ADR-0226](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0226-the-planner-names-one-more-read-beside-its-plan-and-the-loop-services-it-into-the-supply.md)), and the plan goes on to the step runner with no return after an effect. The direction would change all three.
- A plan is immutable and a changed plan names the one it replaces (`supersedes`): **Built**, [ADR-0228](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0228-a-serviced-read-may-revise-the-plan-once-and-the-turn-stops-looking-at-a-bound-or-a-deadline.md), on Action plan.
- A plan grants no permission, and capability names inform proposals only: **Built**, [ADR-0211](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0211-the-planner-is-told-which-capabilities-exist-and-an-act-nothing-advertises-is-declined.md).
- The earlier Plan revision, Request lifecycle, Task lifecycle, Understanding the request and Investigating the request pages described the built loop and the retired six-phase model; they remain in the wiki's Git history.

</details>
