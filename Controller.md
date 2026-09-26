[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → **Controller**

## How does the hub take an activation through its phases?

The **controller** is the part of the hub that takes each [activation](https://github.com/leonapivato/ai-assistant/wiki/Activations) through its **phases**. A phase does one job, adds what it found to the activation's episode and hands back. The controller decides by rules which phase runs next, and when processing is done. It is like the part of a human mind that decides what to attend to next, while other parts do the work.

```mermaid
flowchart LR
    A["Activation"] --> C["Controller<br/>chooses the next phase by rules<br/>not yet implemented"]
    C -->|"runs"| U["Understanding"]
    U -->|"returns its outcome"| C
    C -.->|"runs"| L["Later phases<br/>not yet implemented"]
    L -.->|"return their outcomes"| C
    U -->|"adds its result"| E["The activation's episode"]
    L -.->|"add their results"| E
    click A "https://github.com/leonapivato/ai-assistant/wiki/Activations"
    click U "https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation"
    classDef unbuilt stroke-dasharray: 5 5
    class C,L unbuilt
```

## The parts

| Part | What it does |
| --- | --- |
| **Phase** | Does one job on the activation, such as understanding it. It reads what it needs, adds its result to the episode and returns an outcome. It never chooses what runs next. |
| **Controller** | Reads each outcome and what the episode holds, then runs the next phase or ends processing. |
| **Episode** | The activation's shared record. Every phase adds its result there, and later phases read earlier results from it. |

## How the controller chooses

**Rules choose, and judgment comes from phases.** Each choice is a rule applied to the outcome a phase returned and to what the episode holds. Where a rule needs judgment, such as whether an open question matters enough to ask the user about, a phase makes that judgment and returns it as its outcome, and the rule reads it. The controller never calls a model itself. Every path can be traced to a rule and a recorded outcome, and nothing written inside an activation can steer the controller directly. If a phase that judges fails, the controller falls back to a fixed default.

**The usual order is only usual.** Most activations pass through the phases in the same order. The controller can also skip a phase with nothing to do, run a phase again, or go back when a later phase learns something that changes an earlier result. A new result never overwrites an earlier one. It is added to the episode alongside it, as a new version.

## Limits no path can cross

**Some orders are fixed.** Nothing acts in the world before permission covers it, and nothing is reported as done beyond what the evidence shows. These are guards the controller cannot route around, not just the usual order.

**Processing always ends.** It has a deadline and a limit on how many phases it runs, and the controller ends it when phases stop making progress. However it ends, the episode is recorded.

**Some activations end before any phase.** A direct command about the assistant's own memory, such as asking it to forget something, is handled on its own. An activation with no words, such as speech that could not be transcribed, gives understanding nothing to read. Resuming earlier work brings no new input. The episode records which of these happened.

## One activation, not one goal

**The controller runs one activation's processing.** A goal, such as a trip being planned, can span many activations. Each activation gets its own processing, which reads the goal and may add to it, instead of one long run carrying the goal from start to finish. When processing needs something from the user, it asks and ends, and the answer arrives as a new activation.

## The phases

| Phase | The question it answers |
| --- | --- |
| [Understanding](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) | What is this activation? |

*Placeholder: the phases after understanding will be added here once they are designed.*

## Design ideas under discussion

*Working notes between the owner and Claude. Nothing here is settled.*

### 1. Choose by what is missing, not by a fixed chain

Two ways a controller can choose:

- **A transition table.** Each phase outcome maps to the next phase: "understood, with open matters → triage". It is simple and easy to draw, but every way back needs its own edge, and the table grows with every combination.
- **Readiness, like a build system.** Each phase declares what it needs from the episode and what it adds. The controller runs whichever phase's result is missing or out of date. When a phase adds a new version of something, everything that depended on the old one becomes out of date and runs again. Going back is not a special move. It falls out of a result changing.

Claude leans towards readiness. It matches "the order is only usual": the usual order is just the order results are usually needed in.

```mermaid
flowchart LR
    U["Understanding<br/>needs: the activation<br/>adds: understanding"] --> O["Next phase<br/>needs: understanding<br/>adds: …"]
    O --> R["…"]
    X["A later phase adds<br/>a new understanding version"] -.->|"marks out of date"| O
```

### 2. Processing aims at an end result, chosen early

Readiness needs something to aim at. A conversation turn needs a reply. An informational event may need nothing but a record. A request to act needs an outcome and a report. The end result could be chosen by rule from the channel and the understanding, and could change if a later version of the understanding changes it.

### 3. A closing phase always runs

However processing ends, whether done, out of time, refused or failed, one closing phase runs last. On a conversation it gives the user an honest account. The controller keeps a reserve of time for it, as the investigation loop keeps a reserve to answer with.

### 4. Asking ends processing

When processing needs something from the user, it asks and ends. The question is kept where the assistant keeps what it is waiting on (#2561, item 4), so the answer's own understanding finds it in its window and connects the two. Nothing stays running while the user thinks, a restart loses nothing, and an ignored question costs nothing. Approvals could work the same way.

### 5. Rule sets by kind of activation

A conversation turn, a spoken turn and an informational event need different rules: an event never leads to action, a spoken turn sees no other channels. The channel picks the rule set, and the guards apply to all of them.

### 6. Between phases is the safe point

The controller only acts between phases. That is where it checks the deadline and budget, and where a newer activation can interrupt this one, as "cancel that" should. Nothing is ever cut off halfway through a phase.

### 7. Every choice is recorded

Each choice goes into the episode with the rule that made it and what the rule read. "Why did it do that?" can then be answered from the record, and the rules can be tested with every phase outcome faked, including that processing always ends and no guard is ever crossed.

### Open questions

- Two activations at once: a user sends two messages quickly, or a notice arrives mid-turn. Does each run its own processing, and what happens when both touch the same goal?
- What is the next phase after understanding? A likely candidate answers "what is this activation for?", relating it to goals and choosing the end result of idea 2.

## Explore deeper

| Page | What you'll understand |
| --- | --- |
| [Understanding an activation](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) | The understanding phase: how the hub works out what an activation is from the context it has at hand. |
| [Riverside example](https://github.com/leonapivato/ai-assistant/wiki/Riverside-example) | One situation followed across the phases. |

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Activations](https://github.com/leonapivato/ai-assistant/wiki/Activations) | What an activation is made of, and whose input carries authority. |

<details>
<summary>Sources and verification</summary>

Checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-26. The source code is unchanged at [d2c25133](https://github.com/leonapivato/ai-assistant/commit/d2c25133).

- The controller, choosing by rules, judgment only through a phase's outcome, and a fixed default when a judging phase fails: **Direction, not ratified** (owner, 2026-09-26). The engine runs a fixed order of stages: routing, understanding, goal association and planning on a conversation, and the event summary on an event ([ADR-0276](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0276-an-activation-is-understood-before-it-is-associated-and-the-understanding-is-retained-with-its-episode.md) §5, [engine](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/orchestration/engine.py#L11861)). The planned code name is `ActivationController` in `orchestration/`, next to the `*Stage` classes that implement the phases.
- Wording: a **phase** is a part of an activation's processing, named by its job rather than numbered, because the order is not fixed. The code's unit of work is a **stage** (`UnderstandingStage` and the other `*Stage` classes). A phase is carried out by a stage, and some stages are no phase, such as routing before understanding and the background stages for consolidation, observation and ingestion (owner, 2026-09-26).
- No model output decides the path: the direction extends [ADR-0249](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0249-the-goal-carries-its-interpretation-the-attempt-carries-the-phase-and-the-planner-returns-its-understanding.md) §6's writer clause (**Built** for goal attempts), under which orchestration stamps an attempt's phase and no model output writes it.
- Skipping, running again and going back: **Direction, not ratified** (owner, 2026-09-26). It would supersede ADR-0249 §6's rule that an attempt's phase "advances in that order and never moves backwards".
- A new result added as a version, never overwriting: **Built** for the understanding, as a carrier, ADR-0276 §7. Who writes later versions is part of the phase redesign.
- Fixed orders and the step limit: **Direction, not ratified** (owner, 2026-09-26). Permission before action carries forward the rules on [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval), including [ADR-0148](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0148-an-egress-call-is-authorised-as-one-whole-and-nothing-in-it-moves-after-the-ruling.md). The nearest built bound is an attempt's investigation allowance and its limit on unproductive rounds ([ADR-0251](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0251-an-attempt-investigates-in-bounded-rounds-over-typed-read-outcomes-and-keeps-a-reserve-to-answer-with.md)).
- The deadline, and the episode recorded however processing ends: **Built**, ADR-0276 §5 and [ADR-0275](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0275-an-episode-records-one-activation-after-processing-ends.md) §8.
- Activations that end before any phase (routed, no text, no input, not reached): **Built**, ADR-0276 §5, recorded as the understanding's omission.
- One activation, not one goal: **Direction, not ratified** (owner, 2026-09-26), following [#2544](https://github.com/leonapivato/ai-assistant/issues/2544), which keeps an activation's understanding apart from the overarching goals it may relate to.

</details>
