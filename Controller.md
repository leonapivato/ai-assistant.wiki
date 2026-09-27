[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → **Controller**

## How does the hub take an activation through its phases?

The **controller** is the part of the hub that takes each [activation](https://github.com/leonapivato/ai-assistant/wiki/Activations) through its **phases**. A phase does one job, adds what it found to the activation's episode and hands back. The controller decides by rules which phase runs next, and when processing is done. It is like the part of a human mind that decides what to attend to next, while other parts do the work.

*Working record: everything below the parts table is the direction agreed on 2026-09-26, written down so nothing is lost. It is not polished and not ratified.*

![Phases in their usual order on the left: recall, understanding, planning, a barrier (no action on a plan older than the latest recall finding), authorizing, acting on reads and acts, digesting outside content into evidence, closing, and processing ends. Unstructured read results go to digesting, whose evidence returns to planning. Structured results and failed actions return to planning directly. After actions in the world, acting leads to closing, whose report goes back through authorizing to be delivered, and a delivered reply or question ends processing. When an action needs approval, authorizing sends processing back to planning to ask. On the right, the activation's episode grows as each phase adds to it. A recall hook runs in parallel, set off by new understanding versions, read results, effects and evidence, adds recalled memories, and sends processing back to understanding only when a finding contests a reference. The controller reads the episode to choose what runs next.](images/controller-workflow.svg)

*Open* [Recall](https://github.com/leonapivato/ai-assistant/wiki/Recall) · [Understanding](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) · [Riverside example](https://github.com/leonapivato/ai-assistant/wiki/Riverside-example)

## The parts

| Part | What it does |
| --- | --- |
| **Phase** | Does one job on the activation, such as understanding it. It reads what the hub gives it, adds its result to the episode and returns an outcome. It never chooses what runs next. |
| **Controller** | Reads each outcome and what the episode holds, then runs the next phase or ends processing. |
| **Episode** | The activation's shared record. Every phase adds its result there, and later phases read earlier results from it. Nothing in it is rewritten; a changed result is a new version. |
| **Recall hook** | Runs beside the phases. When the episode gains something new, it searches memory again and either adds quietly or marks results out of date. |
| **Commitment** | The assistant's own open work that outlives one activation, kept outside the episode. See [Commitments](#commitments). |

## How the controller chooses

**Rules choose, and judgment comes from phases.** Each choice is a rule applied to the outcome a phase returned and to what the episode holds. Where a rule needs judgment, a phase makes that judgment and returns it as its outcome, and the rule reads it. The controller never calls a model itself. Every path can be traced to a rule and a recorded outcome, and nothing written inside an activation can steer the controller directly. Every choice is recorded. If a phase that judges fails, the controller falls back to a fixed default.

**Readiness, not a script.** The controller runs whatever result is missing or out of date. Understanding is out of date when the recall hook marks it so; a plan is out of date when a newer understanding, recall finding, result or evidence exists than the one it was built on.

**The usual order is only usual.** Most activations pass through the phases in the drawn order. The controller can also skip a phase with nothing to do, run a phase again, or go back when a later phase learns something that changes an earlier result.

## The phases

| Phase | The question it answers | Model calls | What it adds to the episode |
| --- | --- | --- | --- |
| [Recall](https://github.com/leonapivato/ai-assistant/wiki/Recall) | What does the assistant already know that might bear on this? | None, a search | Memories and candidate commitments, each with kind, identifier, excerpt and how it was found |
| [Understanding](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) | What is this activation? | One | A version of the understanding: meaning, references settled (now including from recalled memories), relationships to commitments and the user's goals, unresolved matters |
| Planning | What should the assistant do? | One per round | A plan: reads, acts, where and how to reply, commitments to start or update. With no world actions, the composed reply itself |
| Authorizing | Is each action allowed? | None (rules and existing approvals) | Authorizations, or "needs approval" |
| Acting | Run the authorized actions | None | Read results and effects, failures included, and the delivered reply or question |
| Digesting | What does this outside content actually say? | One per unstructured result, no capabilities | Evidence |
| Closing | Did it work, and what is the report? | One | A verified report to deliver. Runs only after actions in the world |

**Recall** runs first and needs no model. Its cues are the activation's words, the recent window of whatever channel it came on, and open commitments chosen by rule (open in this channel instance, recently engaged) plus search. It searches long-term knowledge (beliefs, preferences, the user's goals, older episodes), commitments, and procedural memory once understanding's meaning names the task. It never interprets or resolves anything. See [Recall](https://github.com/leonapivato/ai-assistant/wiki/Recall).

**Understanding** is one call that now sees the recalled memories and commitments. It took over what was briefly called *assessment*: settling references from memory, relating the activation to commitments and the user's goals, and recording what stays unresolved. Recalled items get labels (such as M1, C1) the model can cite, which needs new referent kinds. Relationships may need types, such as *continues* versus *concerns*.

**Planning** sees the assistant's capabilities and chooses every action: reads, acts, where and how to reply, and starting or updating commitments. Its first output can be "read these, then plan again", and each read carries the question it is meant to answer. For an unresolved matter it decides whether to investigate, ask the user, or go ahead on a stated assumption. When no action in the world is needed, it composes the reply itself.

**Reads are actions, like acts.** Both are tool calls chosen by planning, authorized, and run by acting. They differ in their rules: reads guard what is disclosed to whom, and are safe to retry and to run in parallel. There is no separate investigating phase.

**Digesting** is a model call with no capabilities that turns raw outside content (a web page, an email) into evidence. It is skipped by rule for structured results, such as a weather API's numbers.

**Closing** verifies what was done against the evidence and composes the report. It runs only after actions in the world, never for a pure answer.

**Replying is composing plus delivering.** Composing is a model call (planning or closing). Delivering is an action in acting, so it passes authorizing like any other, and it can stream.

**A failed action returns to planning**, with the failure recorded as a result. **"Needs approval" returns to planning** to ask the user (see [Asking the user](#asking-the-user)).

## Context rules

The exact list of what each phase sees is left to build time. Two rules are fixed:

1. **A call that can choose actions never reads raw outside content.** It reads only what understanding or digesting has turned into records. This is why digesting exists.
2. **Context is provided by the hub.** Phases do not fetch their own context; the hub assembles it from the episode and the stores.

Ideas for planning's context, not decided: the capabilities (filtered when there are many), a summary of standing authority, conduct preferences, recalled procedures.

**Why understanding and planning stay separate calls:** different trust (planning can choose actions, understanding cannot), the recall hook needs understanding's result before a plan exists, a standalone understanding record is worth keeping, and each call does better at one judgment. A fast path that merges them for trivial activations is possible later.

## How many model calls

A judgment is split into its own call only for one of these reasons: it is a different judgment, it runs under different trust, it loops, or it is often skipped. Minimizing latency matters more than minimizing call count, so parallel calls are fine.

Rough costs:

| Activation | Calls |
| --- | --- |
| "What time is it?" | 2: understanding, planning (which composes the reply). Delivery is an action, not a call |
| "Tell me a joke" | 2, the same shape |
| "Compare the campsites near Miller's Pond" | About 5: understanding, planning (reads), digesting (in parallel per page), planning again (composes the comparison) |

## Examples walked through

**What time is it.** Recall finds nothing relevant. Understanding: a question about now. Planning composes from the sense of now, no actions. Authorizing clears delivery; acting delivers.

**Compare the campsites near Miller's Pond.** Recall brings the user's camping preferences and the trip goal. Understanding relates the request to the trip goal. Planning asks for reads: search, then the campsite pages, each with its question. Acting runs them in parallel; digesting turns each page into evidence. The recall hook, set off by the evidence, may add a remembered bad experience at one site. Planning runs again and composes the comparison.

**Book it if the weekend is dry.** Planning starts a commitment with the user's condition and authority attached, and sets a timer. When the timer fires on the internal timer channel, recall brings the commitment by rule, a weather read is planned and run, and if dry the booking is authorized on the commitment's recorded authority and made. Closing verifies and composes the report, which is delivered on a channel that reaches the user.

**The Riverside notice.** An informational event: the channel owes nothing and may notify but never act. Understanding relates it to an open commitment; planning may notify the user. See the [Riverside example](https://github.com/leonapivato/ai-assistant/wiki/Riverside-example).

**Dinner booking fails.** Acting's booking fails; the failure is recorded as an effect and sets off the recall hook. Planning runs again with the failure and either tries another option, asks the user, or reports.

## Channels declare what processing owes

Processing is not always a conversation. Each channel declares what a finished activation owes and what it may never do:

| Channel | What processing owes | Limits |
| --- | --- | --- |
| Conversation | A reply on the same channel | None |
| Spoken | A spoken reply | Nothing private said aloud |
| Informational event | Nothing | May notify, never acts |
| Future sensor or timer channels | Declared per channel | Declared per channel |

Asking the user or notifying them happens on a channel that reaches the user, which may not be the one the activation came on.

## Commitments

A **commitment** is the assistant's own open work that outlives an activation, with the user's instructions attached, such as booking a campsite if the weekend is dry. A user's **goal** is what the user is aiming at; the assistant keeps it as knowledge and has not taken it on. A commitment often serves a goal.

**A commitment is thin.** It holds its status, pointers to the episodes it spans, and only the parts that must be exact: authority limits and effects already made. Everything else is read from the episodes when needed.

**Why commitments are not memory or episode fields:** episodes never change once recorded (ADR-0275 §8), the work spans several episodes, and knowing what is open would otherwise need an unbounded search.

**Who does what:**

| Who | Role |
| --- | --- |
| Planning | Creates, updates and closes commitments, as tool calls run by acting |
| Recall | Finds them: by rule (open in this channel instance, recently engaged) and by search |
| Understanding | Relates the activation to them |
| Acting | Records effects on the commitment automatically |
| Episode reads | Give the details a thin commitment points at |

How commitments are explained to the planner is left to build time.

## Asking the user

Planning starts or updates a commitment marked **waiting on user** and delivers the question. Processing then ends. The answer is a new activation: recall brings the waiting commitment by rule, and understanding relates the answer to it. Approvals work the same way. A question the user ignores leaves the commitment open.

## Timers

When work waits on the world rather than the user, planning sets a timer as a tool call in acting, like a note to self. The timer fires as an activation on an internal timer channel. Acting on it rests on the authority recorded in the commitment.

## Memory commands

A command about the assistant's own memory, such as "forget that" or a guard on who may see something, no longer needs a separate route. It goes through understanding and planning and is carried out as a tool call in acting. Deferred caveat: a forget must also cover a copy recalled into the current episode, and a guard must respect what was already recalled during the activation.

## Limits no path can cross

**Some orders are fixed.** Nothing acts in the world before permission covers it, and nothing is reported as done beyond what the evidence shows.

**The barrier.** No action of any kind, reads included, runs on a plan built before the latest recall finding. The controller waits for any pending recall hook before authorizing.

**Processing always ends.** It has a deadline and a limit on how many phases it runs, and the controller ends it when phases stop making progress. However it ends, the episode is recorded.

**Some activations give understanding nothing to read,** such as speech that could not be transcribed. The episode records it.

## The recall hook

The hook runs in parallel with the phases. It is set off by a new understanding version, read results, effects (failures included) and evidence. Recall's own additions never set it off.

It has two outcomes:

- **A quiet add.** New memories join the episode; the next planning round sees them.
- **Out of date.** When a found item contests a reference, meaning its similarity score relative to the chosen referent's is close to or above it, understanding is marked out of date and runs again. The score is used to decide, never recorded as evidence.

Items it found through outside content are marked as such. It has a limit on runs and on reruns it causes per activation.

## Two activations at once

**Duplicates.** The hub merges mechanical duplicates, such as one utterance heard by two sensors. Understanding relates semantic duplicates, such as the same request typed twice.

**A narrow, late lock.** When two activations concern the same commitment, the lock is per commitment and is taken only before authorizing. The plan also carries the commitment version it was built on, and a version check fails the action if the commitment changed meanwhile, which sends it back to planning.

**Newer goes first.** At the barrier, an activation waits while a newer activation concerning the same commitment is still planning, so "cancel that" wins over the booking it cancels. Controllers never message each other.

**A waiting activation tells the user why,** as its channel allows.

**An action already running is not stopped halfway.** It finishes, and is cancelled or undone after.

## Parallelism

Work runs in parallel within phases: reads, recall's searches, independent actions, digesting per result. Running phases speculatively ahead of their inputs is a later optimization.

## One activation, not one goal

**The controller runs one activation's processing.** Work that spans many activations lives in a commitment. Each activation gets its own processing, which reads the commitment and may update it, instead of one long run carrying it from start to finish.

## Open questions

- A holding reply ("looking into it") while a long activation works: open.
- Whether a preference can authorize an action: deferred by the owner.
- Known versus uncertain failures: not a design-level question for now.
- The forget and guard caveat above.
- The numbers: deadline, phase limit, hook runs, reruns, recall result bounds, the score margin.
- How a failing phase is reported, beyond the fixed default.
- How commitments are explained to the planner.
- Relationship types (continues, concerns).
- Overlap with the old-design pages [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning), [Execution](https://github.com/leonapivato/ai-assistant/wiki/Execution), [Request lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle) and [Task lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Task-lifecycle), left for later.

## Explore deeper

| Page | What you'll understand |
| --- | --- |
| [Understanding an activation](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) | The understanding phase: how the hub works out what an activation is from the context it has at hand. |
| [Recall](https://github.com/leonapivato/ai-assistant/wiki/Recall) | How the assistant brings long-term memories to hand for an activation, without interpreting them. |
| [Riverside example](https://github.com/leonapivato/ai-assistant/wiki/Riverside-example) | One situation followed across the phases. |

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Activations](https://github.com/leonapivato/ai-assistant/wiki/Activations) | What an activation is made of, and whose input carries authority. |
| [Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels) | The channels activations arrive on. |
| [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) | The rules authorizing carries forward. |

<details>
<summary>Sources and verification</summary>

Checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-26. The source code is unchanged at [d2c25133](https://github.com/leonapivato/ai-assistant/commit/d2c25133).

- Everything on this page about the controller, the phases after understanding, recall, the hook, the barrier, commitments, channels' obligations, timers, locking and parallelism: **Direction, not ratified** (owner, 2026-09-26).
- What is built: the engine runs a fixed order of stages: routing, understanding, goal association and planning on a conversation, and the event summary on an event ([ADR-0276](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0276-an-activation-is-understood-before-it-is-associated-and-the-understanding-is-retained-with-its-episode.md) §5, [engine](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/orchestration/engine.py#L11861)). The planned code name is `ActivationController` in `orchestration/`, next to the `*Stage` classes.
- Wording: a **phase** is a part of an activation's processing, named by its job rather than numbered. The code's unit is a **stage** (`UnderstandingStage` and the other `*Stage` classes); some stages are no phase, such as routing and the background stages for consolidation, observation and ingestion (owner, 2026-09-26).
- The direction would supersede, once ratified:
  - [ADR-0249](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0249-the-goal-carries-its-interpretation-the-attempt-carries-the-phase-and-the-planner-returns-its-understanding.md) §6's rule that an attempt's phase "advances in that order and never moves backwards".
  - ADR-0276 §1's exclusion of long-term memory from understanding (recall now runs first and understanding sees its result).
  - [ADR-0274](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0274-channel-input-and-reply-contract.md) §7's rule that an informational event takes no action, which becomes a channel's declared limits.
  - Routing of memory commands before understanding (ADR-0276 §5), which becomes tool calls.
- What the direction relies on, as built:
  - ADR-0249 §6's writer clause: orchestration stamps the phase and no model output writes it.
  - [ADR-0275](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0275-an-episode-records-one-activation-after-processing-ends.md) §8: an episode is recorded once processing ends and never changes; this is why commitments live outside it.
  - ADR-0276 §7: a new understanding is added as a version.
  - [ADR-0251](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0251-an-attempt-investigates-in-bounded-rounds-over-typed-read-outcomes-and-keeps-a-reserve-to-answer-with.md): the nearest built bound on investigation rounds.
  - [ADR-0148](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0148-an-egress-call-is-authorised-as-one-whole-and-nothing-in-it-moves-after-the-ruling.md): an egress call is authorized as one whole, carried into authorizing.
  - The plan store's version checks, the model for the commitment version check.
  - ADR-0244's parked reads, the nearest built thing to a commitment waiting on the user; how parking maps onto commitments is open.
- New referent kinds for recalled items, and relationship types, change `ActivationUnderstanding` (ADR-0276 §2) and need an ADR.

</details>
