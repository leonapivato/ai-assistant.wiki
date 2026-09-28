[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → **Controller**

## How does the hub take an activation through its phases?

The **controller** is the part of the hub that takes each [activation](https://github.com/leonapivato/ai-assistant/wiki/Activations) through its **phases**. A phase does one job, adds what it found to the activation's episode and hands back. The controller decides by rules which phase runs next, and when processing is done, like the part of a human mind that decides what to attend to next while other parts do the work. It runs one activation at a time; a matter that spans several activations is held together by a [story](https://github.com/leonapivato/ai-assistant/wiki/Stories).

![Phases in their usual order on the left: recall, understanding, planning (which waits for any pending recall), authorizing, acting on reads and acts, digesting outside content into evidence, closing (which also waits for any pending recall), and processing ends. Unstructured read results go to digesting, whose evidence returns to planning. Structured results, failed actions and effects while the plan has steps left return to planning. When the plan is done after actions in the world, acting leads to closing, whose report goes back through authorizing to be delivered, and a delivered reply or question ends processing. When an action needs approval, authorizing sends processing back to planning to ask. On the right, the activation's episode grows as each phase adds to it and is linked into its stories. A recall hook runs in parallel, set off by new understanding versions, read results, effects and evidence, adds recalled memories, and sends processing back to understanding only when a finding contests a reference. The controller reads the episode to choose what runs next.](images/controller-workflow.svg)

*Open* [Recall](https://github.com/leonapivato/ai-assistant/wiki/Recall) · [Understanding](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) · [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) · [Authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) · [Acting](https://github.com/leonapivato/ai-assistant/wiki/Acting) · [Episodes](https://github.com/leonapivato/ai-assistant/wiki/Episodes) · [Stories](https://github.com/leonapivato/ai-assistant/wiki/Stories)

## The parts

| Part | What it does |
| --- | --- |
| **Phase** | Does one job on the activation. It reads what the hub gives it, adds its result to the episode and returns an outcome. It never chooses what runs next. |
| **Controller** | Reads each outcome and what the episode holds, then runs the next phase or ends processing. |
| **Episode** | The activation's shared record. Every phase adds its result there, and nothing in it is rewritten; a changed result is a new version. |
| **[Story](https://github.com/leonapivato/ai-assistant/wiki/Stories)** | The episodes that belong together, with how each relates. |
| **[Recall hook](https://github.com/leonapivato/ai-assistant/wiki/Recall#the-recall-hook)** | Runs beside the phases. When the episode gains something new, it searches memory again and either adds quietly or sends processing back to understanding. |
| **Timer** and **watch** | Notes to self set by planning. A timer fires at a time; a watch fires when something expected arrives. Both point at a story. |

## How the controller chooses

**Models propose, rules decide.** Each choice is a rule applied to the outcome a phase returned and to what the episode holds. Where a choice needs judgment, a phase makes that judgment and the rule reads its outcome. The controller never calls a model, every choice is recorded, and nothing written inside an activation can steer it. If a phase that judges fails, the controller falls back to a fixed default.

**Readiness, not a script.** The controller runs whatever is due:

| When the episode gains | What becomes due |
| --- | --- |
| A new understanding version | Planning starts over |
| Read results or evidence | The next planning round |
| Effects of actions in the world, while the plan has steps left | The next planning round |
| Effects of actions in the world, when the plan is done | Closing |
| A contest from the recall hook | Understanding runs again |

**Planning and closing never start while a recall hook run is pending,** so nothing can appear during planning that the plan missed.

**The usual order is only usual.** The controller can skip a phase with nothing to do, run one again, or go back when a later phase learns something that changes an earlier result.

## The phases

| Phase | The question it answers | Model calls | What it adds to the episode |
| --- | --- | --- | --- |
| [Recall](https://github.com/leonapivato/ai-assistant/wiki/Recall) | What does the assistant already know that might bear on this? | None | Memories, with where each came from |
| [Understanding](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) | What is this activation? | One | Its meaning, settled references, the stories it belongs to, and what stays unresolved |
| [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) | What should the assistant do? | One per round | A plan of reads, acts, timers, watches and where to reply; with nothing to do in the world, the reply itself |
| [Authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) | Is each action allowed? | None | Authorizations, or a need to ask |
| [Acting](https://github.com/leonapivato/ai-assistant/wiki/Acting) | Run the authorized actions | None | Results and effects, each done, not done or unknown, and the delivered reply or question |
| Digesting | What does this outside content say? | One per unstructured result | Evidence |
| Closing | Did it work, and what is the report? | One | A report checked against the evidence |

**Reads are actions, like acts.** Both are chosen by planning, authorized and run by acting; reads have their own rules about what is disclosed to whom. Setting a timer or watch, writing memory and linking a story are actions too, but inside the assistant, so they never make closing due.

**Replying is composing plus delivering.** Planning or closing composes the reply; delivering it is an action like any other, output on a channel.

**Planning reads the activation's stories.** When a story holds an earlier plan, planning takes it up, changes it or drops it, the way a human remembers what they meant to do and reconsiders it.

## What each call may read

1. **A call that can choose actions never reads raw outside content.** Outside content passes through exactly one of two readers when it enters: understanding for an activation's input and digesting for a read's result. Neither can choose actions. Everything else sees only their records, which keep the mark of where the content came from.
2. **The hub provides the context.** Phases do not fetch their own; the hub assembles it from the episode, the stories and the stores.
3. **Every model call cites what it relies on,** by labels the hub checks against what it supplied. The episode keeps apart what was available, what the model cited and what processing linked. A cite is the model's own account, not proof of influence; the observer, explanations and salience use cites, and no safety rule depends on them alone.

## Authority

**Only the user's own input grants authority,** and judgment can always take it away but never add it.

| The user… | What it authorizes |
| --- | --- |
| Gives a direct instruction | The action it names, with the values the user stated or that are obvious from context. Anything material planning had to choose is asked about first. |
| Says yes to a question | One approval for each part the question showed, each spent by its own effect. Limits shared across parts, such as a total budget, are checked across the group. |

**Approval covers the end result, not each step.** The question is generated from its parts and limits, so what the user saw is what gets checked. Inside those limits, planning chooses the steps freely. An effect that is not one of the parts shown needs a new approval.

**Outside content decides whether, never what, where or to whom.** A condition the user set can be checked against outside content, such as a forecast. The destination, recipient and amounts come from the user. Outside content may suggest them, but only as a question that shows them plainly.

**The current approvals are computed by rule from the story,** checked again just before acting. How authorizing does this belongs to the design of that phase.

## Two activations at once

| Rule | Why |
| --- | --- |
| Activations still in progress, with their effects, are visible on every channel | A newer activation can see and relate to one that has not finished |
| Before an action in the world, an activation waits once for the user's inputs that have already arrived but are not yet understood | A correction a second later is not too late, and continued talk cannot hold an action up |
| A newer input takes over only when it changes or cancels the same story's work | "Actually Sunday" takes over a booking; "thanks!" does not |
| The user's input outranks timers and events | A timer never overrides what the user just said |
| Concurrent actions lock on the thing being acted on, and recheck it after taking the lock | Two activations cannot book the same thing twice |

An action already running is not stopped halfway; cancelling it afterwards is a new action.

## Channels

Activations arrive on activating [channels](https://github.com/leonapivato/ai-assistant/wiki/Channels), and every output, a reply, a question, a read or an act, leaves on a channel. A read goes out on a service channel and its answer comes back to the activation that is waiting. The controller reads two things a channel declares:

| What a channel declares | What the controller does with it |
| --- | --- |
| What a finished activation owes it | Makes sure it is delivered: a text chat is owed a reply; an inbox is owed nothing, though the user may be notified; a timer is owed what its story's plan calls for, and acts only under the story's current approvals |
| Who may perceive its output | Holds it to everything sent there, so nothing private goes out where others may perceive it |

The user is asked or notified on a channel that reaches them. Input that is outside content, such as an email, takes a cheaper path: when understanding links it to no story and finds nothing that needs the user, planning is skipped.

## Limits no path can cross

- **Nothing acts in the world before authority covers it,** and nothing is reported as done beyond what the evidence shows.
- **Two deadlines:** after the start deadline no new action begins; the finish deadline leaves room for running actions, closing and the reply.
- **An unknown outcome is never treated as a failure.** Nothing repeats it or does the same thing another way until a read checks what happened or the user is asked.
- **Effects, timers and watches are durable** from the moment they happen or are set.
- **Processing always ends.** A limit on phases, and an end when no progress is made.
- **An owed reply is never dropped.** When processing cannot finish on a channel that owes a reply, the controller delivers a fixed message without a model call, listing any effects that did happen.

## How many model calls

A judgment gets its own call only when it is a different judgment, runs under different trust, loops, or is often skipped. Latency matters more than the number of calls, so calls run in parallel where they can.

| Activation | Calls |
| --- | --- |
| A quick question, such as the time | 2: understanding and planning |
| Comparing a few campsites from the web | About 5: understanding, planning, digesting per page in parallel, planning again |
| An event that joins no story and needs nothing | 1: understanding |

## Example

The user asks to book Riverside for Saturday if the weekend is dry. Recall brings the trip's earlier episodes, and understanding links the request into the trip's story. Planning asks to confirm the site and price, and sets a timer on the story. The user says yes, then "actually make it Sunday", which changes the story, and yes again. When the timer fires, planning reads the story, a weather read decides whether, and authorizing checks the story's current approval: Sunday, that site, that price. Acting books it, closing checks the confirmation, and the report reaches the user. The [Stories](https://github.com/leonapivato/ai-assistant/wiki/Stories#example) page shows the same trip as links.

## Explore deeper

| Page | What you'll understand |
| --- | --- |
| [Understanding an activation](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) | How the hub works out what an activation is from the context it has at hand. |
| [Recall](https://github.com/leonapivato/ai-assistant/wiki/Recall) | How long-term memories are brought to hand for an activation, and how the recall hook keeps them current. |
| [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) | How the assistant decides what to do, in rounds. |
| [Authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) | How each proposed action is checked, by rule, before it runs. |
| [Acting](https://github.com/leonapivato/ai-assistant/wiki/Acting) | How authorized actions run, and how their results are recorded. |
| [Episodes](https://github.com/leonapivato/ai-assistant/wiki/Episodes) | What the record of one activation holds, and why it never changes once written. |
| [Stories](https://github.com/leonapivato/ai-assistant/wiki/Stories) | How episodes that belong together are linked across activations. |
| [Riverside example](https://github.com/leonapivato/ai-assistant/wiki/Riverside-example) | One situation followed across the phases. |

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Activations](https://github.com/leonapivato/ai-assistant/wiki/Activations) | What an activation is made of. |
| [Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels) | The media activations arrive on and output leaves by, and what each declares. |
| [Outside-content lineage](https://github.com/leonapivato/ai-assistant/wiki/Outside-content-lineage) | The built rule that outside content can never change a call's destination, which the authority rules extend. |

<details>
<summary>Sources and verification</summary>

Checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-27. The source code is unchanged at [d2c25133](https://github.com/leonapivato/ai-assistant/commit/d2c25133). What is built and the channel claims were rechecked at [851200b5](https://github.com/leonapivato/ai-assistant/commit/851200b5) on 2026-09-28.

- The controller, its phases and their order, readiness, the recall wait, what each call may read, cites, authority, concurrency, what the controller reads from channels, the limits, timers and watches: **Direction, not ratified** (owner, 2026-09-26 and 2026-09-27, refined through three rounds of scenario stress tests).
- What is built: the controller's skeleton. `ActivationController` ([`controller.py`](https://github.com/leonapivato/ai-assistant/blob/851200b5/src/ai_assistant/orchestration/controller.py)) runs every channel activation's existing stages by ordered readiness rules, calls no model, and records each stage it ran, the rule that made it due and how it ended with the episode: **Built**, [ADR-0280](https://github.com/leonapivato/ai-assistant/blob/851200b5/docs/adr/0280-an-activation-controller-runs-the-stages-by-rules-and-records-every-choice-with-the-episode.md) (M38). Its stages are today's (routing, understanding, goal association, the turn loop, driving a step, composing, the event summary), not yet the phases above; a stage is the code's unit and does not map one to one onto a phase. `resume` of parked work keeps its own path. Recall as the first stage is proposed in ADR-0281 ([#2594](https://github.com/leonapivato/ai-assistant/pull/2594), M39).
- Wording: a **phase** is a part of an activation's processing, named by its job rather than numbered; the code's unit is a **stage**, and some stages, such as routing and the background stages, are no phase (owner, 2026-09-26).
- The direction would supersede, once ratified:
  - [ADR-0249](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0249-the-goal-carries-its-interpretation-the-attempt-carries-the-phase-and-the-planner-returns-its-understanding.md) §6's rule that an attempt's phase "advances in that order and never moves backwards".
  - ADR-0276 §1's exclusion of long-term memory from understanding.
  - [ADR-0274](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0274-channel-input-and-reply-contract.md) §7's informational-event processing, which takes no action; events become activations like any other, and the current events channel will be replaced or changed to match.
  - Routing of memory commands before understanding (ADR-0276 §5); memory commands become understanding, planning and tool calls.
  - [ADR-0148](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0148-an-egress-call-is-authorised-as-one-whole-and-nothing-in-it-moves-after-the-ruling.md)'s binding of an approval to one exact call, and the [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) page's "the answer path resumes the recorded call".
  - [ADR-0244](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0244-a-confirm-on-a-search-parks-as-a-durable-question-and-the-answer-runs-that-exact-read-once.md)'s parked question as its own record; the question lives in its story.
- What the direction relies on, as built:
  - ADR-0249 §6's writer clause: orchestration stamps the phase and no model output writes it.
  - [ADR-0275](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0275-an-episode-records-one-activation-after-processing-ends.md) §8: an episode is recorded once processing ends and never changes.
  - ADR-0276 §7: a new understanding is added as a version.
  - [ADR-0251](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0251-an-attempt-investigates-in-bounded-rounds-over-typed-read-outcomes-and-keeps-a-reserve-to-answer-with.md): the nearest built bound on investigation rounds, and its reserve to answer with.
  - [ADR-0192](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0192-an-authorisation-is-spent-by-the-act-it-authorises-and-the-trail-gains-an-invocation-row.md): an authorisation is spent by the act it authorises (one approval per part), and its indeterminate outcome, the built form of "unknown".
  - [Outside-content lineage](https://github.com/leonapivato/ai-assistant/wiki/Outside-content-lineage): "Outside content can never change a call's destination", extended to what, where and to whom.
- Cites and the available / cited / linked distinction follow [#2528](https://github.com/leonapivato/ai-assistant/issues/2528).
- New referent kinds for recalled items, story links and cites change `ActivationUnderstanding` (ADR-0276 §2) and need an ADR.

</details>
