[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → **Controller**

## How does the hub take an activation through its phases?

The **controller** is the part of the hub that takes each [activation](https://github.com/leonapivato/ai-assistant/wiki/Activations) through its **phases**. A phase does one job, adds what it found to the activation's episode and hands back. The controller decides by rules which phase runs next, and when processing is done. It is like the part of a human mind that decides what to attend to next, while other parts do the work.

*Working record: everything below the parts table is the direction agreed on 2026-09-26 and revised on 2026-09-27 after a scenario stress test, written down so nothing is lost. It is not polished and not ratified.*

![Phases in their usual order on the left: recall, understanding, planning (which waits for any pending recall), authorizing, acting on reads and acts, digesting outside content into evidence, closing (which also waits for any pending recall), and processing ends. Unstructured read results go to digesting, whose evidence returns to planning. Structured results and failed actions return to planning directly. After actions in the world, acting leads to closing, whose report goes back through authorizing to be delivered, and a delivered reply or question ends processing. When an action needs approval, authorizing sends processing back to planning to ask. On the right, the activation's episode grows as each phase adds to it. A recall hook runs in parallel, set off by new understanding versions, read results, effects and evidence, adds recalled memories, and sends processing back to understanding only when a finding contests a reference. The controller reads the episode to choose what runs next.](images/controller-workflow.svg)

*Open* [Recall](https://github.com/leonapivato/ai-assistant/wiki/Recall) · [Understanding](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) · [Riverside example](https://github.com/leonapivato/ai-assistant/wiki/Riverside-example)

## The parts

| Part | What it does |
| --- | --- |
| **Phase** | Does one job on the activation, such as understanding it. It reads what the hub gives it, adds its result to the episode and returns an outcome. It never chooses what runs next. |
| **Controller** | Reads each outcome and what the episode holds, then runs the next phase or ends processing. |
| **Episode** | The activation's shared record. Every phase adds its result there, and later phases read earlier results from it. Nothing in it is rewritten; a changed result is a new version. It is also where the assistant's notes live for later activations: its plans, the questions it asked and what the user agreed to. |
| **Recall hook** | Runs beside the phases. When the episode gains something new, it searches memory again and either adds quietly or marks the understanding out of date. |
| **Timer** | A note to self set by a tool call. It fires later as an activation and points at the episode that set it. |

## How the controller chooses

**Rules choose, and judgment comes from phases.** Each choice is a rule applied to the outcome a phase returned and to what the episode holds. Where a rule needs judgment, a phase makes that judgment and returns it as its outcome, and the rule reads it. The controller never calls a model itself. Every path can be traced to a rule and a recorded outcome, and nothing written inside an activation can steer the controller directly. Every choice is recorded. If a phase that judges fails, the controller falls back to a fixed default.

**Readiness, not a script.** The controller runs whatever is due:

| When the episode gains | What becomes due |
| --- | --- |
| A new understanding version | Planning starts over |
| Read results or evidence | The next planning round |
| Effects of actions in the world | Closing |
| A contest from the recall hook | Understanding runs again (see [The recall hook](#the-recall-hook)) |

**Planning and closing never start while a recall hook run is pending.** Recall is a search taking milliseconds, so the wait costs nothing, and nothing can appear during planning that the plan missed. This replaced an earlier barrier before authorizing, which rejected nearly every first plan.

**The usual order is only usual.** Most activations pass through the phases in the drawn order. The controller can also skip a phase with nothing to do, run a phase again, or go back when a later phase learns something that changes an earlier result.

## The phases

| Phase | The question it answers | Model calls | What it adds to the episode |
| --- | --- | --- | --- |
| [Recall](https://github.com/leonapivato/ai-assistant/wiki/Recall) | What does the assistant already know that might bear on this? | None, a search | Memories, each with kind, identifier, excerpt, where it came from and how it was found |
| [Understanding](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) | What is this activation? | One | A version of the understanding: meaning, references settled (now including from recalled memories), relationships to earlier episodes and the user's goals, unresolved matters |
| Planning | What should the assistant do? | One per round | A plan: reads, acts, where and how to reply, timers. With no world actions, the composed reply itself |
| Authorizing | Is each action allowed? | None (rules and existing approvals) | Authorizations, or "needs approval" |
| Acting | Run the authorized actions | None | Read results and effects, each with its outcome (done, not done, unknown), and the delivered reply or question |
| Digesting | What does this outside content actually say? | One per unstructured result, no capabilities | Evidence |
| Closing | Did it work, and what is the report? | One | A verified report to deliver. Runs only after actions in the world |

**Recall** runs first and needs no model. Its cues are the activation's words and the recent window of whatever channel it came on. It searches long-term knowledge (beliefs, preferences, the user's goals, older episodes) and procedural memory once understanding's meaning names the task. It never interprets or resolves anything. See [Recall](https://github.com/leonapivato/ai-assistant/wiki/Recall).

**Understanding** is one call that now sees the recalled memories. It took over what was briefly called *assessment*: settling references from memory, relating the activation to earlier episodes and the user's goals, and recording what stays unresolved. Recalled items get labels (such as M1) the model can cite, which needs new referent kinds. Relationships may need types, such as *continues* versus *concerns*.

**Planning** sees the assistant's capabilities and chooses every action: reads, acts, where and how to reply, and timers. Its first output can be "read these, then plan again", and each read carries the question it is meant to answer. For an unresolved matter it decides whether to investigate, ask the user, or go ahead on a stated assumption. When no action in the world is needed, it composes the reply itself. When an earlier episode holds a plan for the same work, planning sees that plan and chooses to take it, change it or drop it, the way a person remembers what they were going to do and reconsiders it.

**Reads are actions, like acts.** Both are tool calls chosen by planning, authorized, and run by acting. They differ in their rules: reads guard what is disclosed to whom, and are safe to retry and to run in parallel. There is no separate investigating phase.

**Digesting** is a model call with no capabilities that turns raw outside content (a web page, a document) into evidence. It is skipped by rule for structured results, such as a weather API's numbers. Planning can ask for a digest with a specific question, such as the flight number in an earlier email.

**Closing** verifies what was done against the evidence and composes the report. It runs only after actions in the world, never for a pure answer.

**Replying is composing plus delivering.** Composing is a model call (planning or closing). Delivering is an action in acting, so it passes authorizing like any other, and it can stream.

**A failed action returns to planning**, with the failure recorded as a result. **"Needs approval" returns to planning** to ask the user (see [Asking the user and approval](#asking-the-user-and-approval)).

## Every model call cites what it relies on

Each model call marks the parts of its output with the labels of the items it relied on (M1, H2, P3 and so on). The hub checks every label against what it supplied, as it already does for understanding. The episode then keeps three kinds of record apart:

| Record | Meaning |
| --- | --- |
| **Available** | The item was recalled or supplied |
| **Cited** | The model named it as relied on. This is the model's own account, not proof of what influenced it |
| **Linked** | Processing resolved a reference to it |

Cites cost a few tokens per call and no new call. They feed the observer (which memory shaped what the assistant did, and so which one a correction puts in question), salience (memories recalled often but never cited can fade), explanations ("why did you pick that?") and the recall hook's rules below.

## Context rules

The exact list of what each phase sees is left to build time. Two rules are fixed:

1. **A call that can choose actions never reads raw outside content.** Outside content passes through exactly one of two readers when it enters: **understanding** for an activation's input (an email, a notification, speech) and **digesting** for a read's result (a web page, a document). Neither can choose actions. Everything else, including planning, closing and recall's excerpts, sees outside content only as understanding's record or digested evidence. A recalled episode about an email shows its understanding, not the email body. Anything derived from outside content keeps that mark as it travels, and an action planned over it asks the user. The two readers reduce injection; the authority rule is what stops it.
2. **Context is provided by the hub.** Phases do not fetch their own context; the hub assembles it from the episode and the stores.

Ideas for planning's context, not decided: the capabilities (filtered when there are many), a summary of standing approvals, conduct preferences, recalled procedures.

**Why understanding and planning stay separate calls:** different trust (planning can choose actions, understanding cannot), the recall hook needs understanding's result before a plan exists, a standalone understanding record is worth keeping, and each call does better at one judgment. A fast path that merges them for trivial activations is possible later.

## How many model calls

A judgment is split into its own call only for one of these reasons: it is a different judgment, it runs under different trust, it loops, or it is often skipped. Minimizing latency matters more than minimizing call count, so parallel calls are fine.

| Activation | Calls |
| --- | --- |
| "What time is it?" | 2: understanding, planning (which composes the reply). Delivery is an action, not a call |
| "Tell me a joke" | 2, the same shape |
| "Compare the campsites near Miller's Pond" | About 5: understanding, planning (reads), digesting (in parallel per page), planning again (composes the comparison) |

The stress test noted: "thanks!" still takes about 3–5 s, a web lookup about 7–9 s (so the holding-reply question matters), closing spends a call just to say "Sent", and digesting runs once per search snippet. The last two are candidates for rule-based skips.

## Examples walked through

**What time is it.** Recall finds nothing relevant. Understanding: a question about now. Planning composes from the sense of now, no actions. Authorizing clears delivery; acting delivers.

**Compare the campsites near Miller's Pond.** Recall brings the user's camping preferences and the trip goal. Understanding relates the request to the trip goal. Planning asks for reads: search, then the campsite pages, each with its question. Acting runs them in parallel; digesting turns each page into evidence. The recall hook, set off by the evidence, may add a remembered bad experience at one site. Planning waits for it, runs again and composes the comparison.

**Book it if the weekend is dry.** Planning asks for approval of the outcome with its limits ("book a site at Riverside for Saturday, up to $45, if the forecast shows under 30% rain"), and sets a timer pointing at this episode. Processing ends. When the timer fires, planning rereads that episode's plan and the approval, and plans the weather read and the booking. Authorizing checks by rule that the booking stays inside the approved limits. If it does, the booking runs with no one present; if anything is outside them, the assistant asks again. Closing verifies and composes the report, delivered on a channel that reaches the user.

**The Riverside notice.** An event activation: understanding relates it to the earlier episode where the user planned the trip, and planning notifies the user. See the [Riverside example](https://github.com/leonapivato/ai-assistant/wiki/Riverside-example).

**Dinner booking fails.** Acting's booking fails; the failure is recorded as an effect and sets off the recall hook. Planning runs again with the failure and either tries another option, asks the user, or reports. If the outcome is **unknown** instead (the request timed out after sending), planning may not try another restaurant until a read checks whether the first booking went through, or the user is asked.

**"Book Riverside for Saturday", then "actually Sunday" two seconds later.** The first activation reaches the point before booking. The second input has already arrived but is not yet understood, so the first waits for it (about a second). Its understanding relates "actually Sunday" to the first activation, which stops before acting. The second activation's planning sees the first one's plan and books Sunday.

## Channels

Every channel brings an activation like any other. Each channel declares what a finished activation owes:

| Channel | What processing owes | Limits |
| --- | --- | --- |
| Conversation | A reply on the same channel | None |
| Spoken | A spoken reply | Nothing private said aloud |
| Event (an email arrived, a calendar change) | Nothing; may notify | Its content is outside content, so any action planned over it asks the user |
| Timer | Whatever the episode that set it planned | Acts only inside the limits the user approved |
| Future sensor channels | Declared per channel | Declared per channel |

The current informational-events channel was mostly for testing. It will be replaced or changed to match this; the "an informational event leads to no action at all" rule is not needed, because only the user's input carries authority.

Asking the user or notifying them happens on a channel that reaches the user, which may not be the one the activation came on.

## Work that spans activations

**There is no separate record of open work.** Commitments, a record of the assistant's own open work, were considered and dropped on 2026-09-27. The notes live in the episodes: the plan, the question asked, what the user agreed to, and the effects.

**Finding earlier work** goes, in order, through short-term memory (the channel window and the episode window, which also covers other channels recently), recall, and the planner reading older episodes. If none of these finds what an input refers to, it is not connected to anything. A "yes" three days later on another device with nothing to attach to is genuinely unclear, and the assistant asks "yes to what?", as a person would.

**Timers** are the one thing recall does not have to find: a timer carries a pointer to the episode that set it.

**Work that waits on the world** is woken by the world's own activation. "Tell me when Ana replies": her email arrives as an event, recall finds the earlier episode, and planning notifies the user.

A general to-do list for the assistant may be worth adding later, for example to answer "what are you working on for me?". It is not needed now.

## Asking the user and approval

**Approval covers the end result, not each step.** The question shown to the user states the outcome with its limits ("book a campsite near Miller's Pond this weekend, under $50"). Inside those limits, planning is free to choose the steps: which searches, site 12 or 14, filling in the form. Authorizing checks **by rule** that each action stays inside the approved limits (the date, the cost, who is affected), never by model judgment, so an outside page cannot argue it into "$58 is basically under $50". Anything outside the limits needs a new approval.

**Asking ends processing.** Planning delivers the question and processing ends. The answer is a new activation: short-term memory or recall finds the episode that asked, understanding relates the answer to it, planning sees the old plan and chooses, and authorizing compares against what the user agreed to. If the details changed since the user was asked (a new price, a full site), the assistant asks again with the new details.

**Only the user's own input approves.** An email that says "yes, go ahead" is outside content, not an approval.

**An ignored question fades,** as it would for a person.

## Memory commands

A command about the assistant's own memory, such as "forget that" or a guard on who may see something, goes through understanding and planning and is carried out as a tool call in acting. How a forget covers copies already recalled into episodes (one idea: redact forgotten items when episodes are read) and how guards apply at delivery are left to the design of those phases.

## Limits no path can cross

**Some orders are fixed.** Nothing acts in the world before permission covers it, and nothing is reported as done beyond what the evidence shows.

**Two deadlines.** After the **start deadline** no new action begins. The later **finish deadline** leaves time for running actions to finish, for closing and for the reply. An action already running is not stopped halfway.

**An unknown outcome is never treated as a failure.** When acting cannot tell whether an action happened, nothing retries it or tries an alternative for the same outcome until a read checks what happened or the user is asked.

**Effects and timers are durable.** The effect of an action in the world is written the moment it happens, not when the episode is recorded, so a crash cannot lose the only record that a booking was made. Timers survive a restart.

**Processing always ends.** It has a limit on how many phases it runs. It stops when no progress is made: the same plan twice, or a set number of rounds without a new result. A failed delivery is retried once, then processing ends. Work that owes nothing ends when the plan has no actions. However it ends, the episode is recorded.

**An owed reply is never silently dropped.** When processing cannot finish on a channel that owes a reply, the controller delivers a fixed "I couldn't finish that" message, with no model call.

**Some activations give understanding nothing to read,** such as speech that could not be transcribed. The episode records it.

## The recall hook

The hook runs in parallel with the phases. It is set off by a new understanding version, read results, effects (failures included) and evidence. Recall's own additions never set it off.

It has two outcomes:

- **A quiet add.** New memories join the episode; the next planning round sees them.
- **A contest.** Understanding is marked out of date and runs again.

A found item **contests** a reference only when all of these hold:

1. **It is new since that understanding version was built.** If understanding already saw it and still chose something else, it cannot contest again. This makes the rule settle.
2. **The reference was settled from long-term memory** (an M label). A reference settled from the channel or episode window stands, because what was just said beats an old memory, and an outside page cannot use the hook to rebind "Ana" to someone else.
3. **Its similarity score is close to or above the chosen referent's.** The score decides; it is never recorded as evidence.
4. **Once a plan exists, the plan cited that reference.** A better match for "mom", mentioned in passing, does not restart a campsite booking that never relied on her.

A reference understanding could not place, plus a candidate from the hook, also reruns understanding.

**After an action,** a contest on a reference the action cited does not rerun anything. It becomes a note for closing ("the invite went to Ana from work; Ana your cousin was also a close match"), and nothing is redone on its own.

**At the rerun limit,** a contest becomes an unresolved matter, so planning sees it and decides.

**Contests are recorded** (fired, dropped or noted). When the same two memories keep contesting, such as two people named Ana, the observer or consolidation can learn what tells them apart, or ask the user once.

The hook has limits on its runs and on the reruns it causes per activation.

## Two activations at once

**Activations still in progress are visible** in short-term memory, as their input and understanding, marked as in progress. A newer activation's understanding can relate to one, just as it relates to a recent episode.

**Before an action in the world, wait once.** The activation takes a snapshot of the user's inputs that have already arrived but are not understood yet, and waits only for those. Input arriving later never counts, and events and timers never count, so continued talk or a busy channel cannot hold an action up. The wait is at most one understanding call and usually none. Reads and replies do not wait.

**A newer related input from the user takes over.** The older activation stops before acting, and the newer one's planning sees its plan and chooses what to keep.

**The user's input outranks timers and events.** They never take over a user's activation; if they touch the same thing, they wait.

**Concurrent actions lock on the thing being acted on,** such as the booking or the message to Ana. The lock is narrow and taken just before acting.

**Duplicates.** The hub merges mechanical duplicates, such as one utterance heard by two sensors. Understanding relates semantic ones.

**An action already running is not stopped halfway.** "Cancel that" after it becomes a new action, such as cancelling the booking.

## Parallelism

Work runs in parallel within phases: reads, recall's searches, independent actions, digesting per result. Running phases speculatively ahead of their inputs is a later optimization.

## One activation, not one goal

**The controller runs one activation's processing.** Work that spans activations lives in episode notes and timers. Each activation gets its own processing, which reads the earlier episodes and may continue the work, instead of one long run carrying it from start to finish.

## Open questions

- A holding reply ("looking into it") while a long activation works.
- Whether a preference can authorize an action: deferred by the owner.
- Known versus uncertain failures beyond the unknown outcome above: not a design-level question for now.
- Forgetting copies already in episodes, and audience rules at delivery: left to the design of those phases.
- Text the user pastes is their input but not their words: understanding should mark it as quoted. Left to the phase design.
- The numbers: deadlines, phase limit, hook runs, reruns, recall result bounds, the score margin, the no-progress round count.
- How a failing phase is reported, beyond the fixed default and the fixed message.
- Relationship types (continues, concerns).
- A general to-do list, later.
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
| [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) | The built approval rules, which approving the end result would change. |

<details>
<summary>Sources and verification</summary>

Checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-26. The source code is unchanged at [d2c25133](https://github.com/leonapivato/ai-assistant/commit/d2c25133).

- Everything on this page about the controller, the phases after understanding, recall, the hook, cites, channels, timers, approval, concurrency, deadlines and parallelism: **Direction, not ratified** (owner, 2026-09-26, revised 2026-09-27 after a six-angle scenario stress test).
- What is built: the engine runs a fixed order of stages: routing, understanding, goal association and planning on a conversation, and the event summary on an event ([ADR-0276](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0276-an-activation-is-understood-before-it-is-associated-and-the-understanding-is-retained-with-its-episode.md) §5, [engine](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/orchestration/engine.py#L11861)). The planned code name is `ActivationController` in `orchestration/`, next to the `*Stage` classes.
- Wording: a **phase** is a part of an activation's processing, named by its job rather than numbered. The code's unit is a **stage** (`UnderstandingStage` and the other `*Stage` classes); some stages are no phase, such as routing and the background stages for consolidation, observation and ingestion (owner, 2026-09-26).
- The direction would supersede, once ratified:
  - [ADR-0249](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0249-the-goal-carries-its-interpretation-the-attempt-carries-the-phase-and-the-planner-returns-its-understanding.md) §6's rule that an attempt's phase "advances in that order and never moves backwards".
  - ADR-0276 §1's exclusion of long-term memory from understanding.
  - [ADR-0274](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0274-channel-input-and-reply-contract.md) §7's informational-event processing, which takes no action; events become activations like any other.
  - Routing of memory commands before understanding (ADR-0276 §5), which becomes tool calls.
  - [ADR-0148](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0148-an-egress-call-is-authorised-as-one-whole-and-nothing-in-it-moves-after-the-ruling.md)'s binding of an approval to one exact call, and the Permission page's "the answer path resumes the recorded call": approval covers an outcome with limits a rule checks.
  - [ADR-0244](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0244-a-confirm-on-a-search-parks-as-a-durable-question-and-the-answer-runs-that-exact-read-once.md)'s parked question as a durable record: the question's episode is the note, and an answer that cannot be connected is not.
- What the direction relies on, as built:
  - ADR-0249 §6's writer clause: orchestration stamps the phase and no model output writes it.
  - [ADR-0275](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0275-an-episode-records-one-activation-after-processing-ends.md) §8: an episode is recorded once processing ends and never changes; this is why effects are written durably as they happen.
  - ADR-0276 §7: a new understanding is added as a version.
  - [ADR-0251](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0251-an-attempt-investigates-in-bounded-rounds-over-typed-read-outcomes-and-keeps-a-reserve-to-answer-with.md): the nearest built bound on investigation rounds, and its reserve to answer with.
  - ADR-0192's indeterminate outcome, the built form of "unknown".
  - Outside-content lineage, carried through understanding and digesting.
- Cites and the available / cited / linked distinction follow [#2528](https://github.com/leonapivato/ai-assistant/issues/2528), the design issue of the blocked observation milestone, whose prerequisite is phase information in episodes.
- New referent kinds for recalled items, relationship types and cites change `ActivationUnderstanding` (ADR-0276 §2) and need an ADR.

</details>
