[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → **Controller**

## How does the hub take an activation through its phases?

The **controller** is the part of the hub that takes each [activation](https://github.com/leonapivato/ai-assistant/wiki/Activations) through its **phases**. A phase does one job, adds what it found to the activation's episode and hands back. The controller decides by rules which phase runs next, and when processing is done. It is like the part of a human mind that decides what to attend to next, while other parts do the work.

*Working record: everything below the parts table is the direction agreed on 2026-09-26 and revised twice on 2026-09-27 after two rounds of scenario stress tests, written down so nothing is lost. It is not polished and not ratified.*

![Phases in their usual order on the left: recall, understanding, planning (which waits for any pending recall), authorizing, acting on reads and acts, digesting outside content into evidence, closing (which also waits for any pending recall), and processing ends. Unstructured read results go to digesting, whose evidence returns to planning. Structured results, failed actions and effects while the plan has steps left return to planning. When the plan is done after actions in the world, acting leads to closing, whose report goes back through authorizing to be delivered, and a delivered reply or question ends processing. When an action needs approval, authorizing sends processing back to planning to ask. On the right, the activation's episode grows as each phase adds to it. A recall hook runs in parallel, set off by new understanding versions, read results, effects and evidence, adds recalled memories, and sends processing back to understanding only when a finding contests a reference. The controller reads the episode to choose what runs next.](images/controller-workflow.svg)

*Open* [Recall](https://github.com/leonapivato/ai-assistant/wiki/Recall) · [Understanding](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) · [Riverside example](https://github.com/leonapivato/ai-assistant/wiki/Riverside-example)

## The parts

| Part | What it does |
| --- | --- |
| **Phase** | Does one job on the activation, such as understanding it. It reads what the hub gives it, adds its result to the episode and returns an outcome. It never chooses what runs next. |
| **Controller** | Reads each outcome and what the episode holds, then runs the next phase or ends processing. |
| **Episode** | The activation's shared record. Every phase adds its result there, and later phases read earlier results from it. Nothing in it is rewritten; a changed result is a new version. It holds the assistant's plan, the question it asked and what the user said. |
| **Story** | The episodes that belong together, with how each relates, such as a camping trip being planned and booked across several activations. See [Stories](#stories). |
| **Recall hook** | Runs beside the phases. When the episode gains something new, it searches memory again and either adds quietly or marks the understanding out of date. |
| **Timer** and **watch** | Notes to self set by tool calls. A timer fires at a time; a watch fires when something arrives, such as an email from the landlord. Both point at a story. |

## How the controller chooses

**Rules choose, and judgment comes from phases.** Each choice is a rule applied to the outcome a phase returned and to what the episode holds. Where a rule needs judgment, a phase makes that judgment and returns it as its outcome, and the rule reads it. The controller never calls a model itself. Every path can be traced to a rule and a recorded outcome, and nothing written inside an activation can steer the controller directly. Every choice is recorded. If a phase that judges fails, the controller falls back to a fixed default. For understanding, the default is the built one: the activation fails, and a channel that owes a reply gets the fixed message (see [Limits](#limits-no-path-can-cross)).

**Readiness, not a script.** The controller runs whatever is due:

| When the episode gains | What becomes due |
| --- | --- |
| A new understanding version | Planning starts over |
| Read results or evidence | The next planning round |
| Effects of actions in the world, while the plan has steps left | The next planning round, which sees the effects ("book the table, then text Ana the time we got") |
| Effects of actions in the world, when the plan is done | Closing |
| A contest from the recall hook | Understanding runs again (see [The recall hook](#the-recall-hook)) |

**Planning and closing never start while a recall hook run is pending.** Recall is a search taking milliseconds, so the wait costs nothing, and nothing can appear during planning that the plan missed.

**The usual order is only usual.** Most activations pass through the phases in the drawn order. The controller can also skip a phase with nothing to do, run a phase again, or go back when a later phase learns something that changes an earlier result.

## The phases

| Phase | The question it answers | Model calls | What it adds to the episode |
| --- | --- | --- | --- |
| [Recall](https://github.com/leonapivato/ai-assistant/wiki/Recall) | What does the assistant already know that might bear on this? | None, a search | Memories, each with kind, identifier, excerpt, where it came from and how it was found |
| [Understanding](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) | What is this activation? | One | A version of the understanding: meaning, references settled (now including from recalled memories), which stories it belongs to and how, the user's goals it bears on, unresolved matters |
| Planning | What should the assistant do? | One per round | A plan: reads, acts, where and how to reply, timers and watches. With no world actions, the composed reply itself |
| Authorizing | Is each action allowed? | None (rules, and the story's current approval) | Authorizations, or "needs approval" |
| Acting | Run the authorized actions | None | Read results and effects, each with its outcome (done, not done, unknown), and the delivered reply or question |
| Digesting | What does this outside content actually say? | One per unstructured result, no capabilities | Evidence |
| Closing | Did it work, and what is the report? | One | A verified report to deliver. Runs only after actions in the world |

**Recall** runs first and needs no model. Its cues are the activation's words and the recent window of whatever channel it came on. It searches long-term knowledge (beliefs, preferences, the user's goals, older episodes) and procedural memory once understanding's meaning names the task. It never interprets or resolves anything. See [Recall](https://github.com/leonapivato/ai-assistant/wiki/Recall).

**Understanding** is one call that now sees the recalled memories. It took over what was briefly called *assessment*: settling references from memory, linking the activation into stories, relating it to the user's goals, and recording what stays unresolved. Recalled items get labels (such as M1) the model can cite, which needs new referent kinds.

**Planning** sees the assistant's capabilities and chooses every action: reads, acts, where and how to reply, and timers and watches. Its first output can be "read these, then plan again", and each read carries the question it is meant to answer. For an unresolved matter it decides whether to investigate, ask the user, or go ahead on a stated assumption. When no action in the world is needed, it composes the reply itself. When the activation belongs to a story, planning sees the story, including earlier plans, and chooses to take a plan, change it or drop it, the way a person remembers what they were going to do and reconsiders it.

**Reads are actions, like acts.** Both are tool calls chosen by planning, authorized, and run by acting. They differ in their rules: reads guard what is disclosed to whom, and are safe to retry and to run in parallel. There is no separate investigating phase.

**Internal actions** (setting a timer or watch, writing memory, linking a story) are tool calls too, but they are not actions in the world: they do not make closing due.

**Digesting** is a model call with no capabilities that turns raw outside content (a web page, a document) into evidence. It is skipped by rule for structured results, such as a weather API's numbers. Planning can ask for a digest with a specific question, such as the flight number in an earlier email.

**Closing** verifies what was done against the evidence and composes the report. It runs only after actions in the world, never for a pure answer.

**Replying is composing plus delivering.** Composing is a model call (planning or closing). Delivering is an action in acting, so it passes authorizing like any other, and it can stream.

**A failed action returns to planning**, with the failure recorded as a result. **"Needs approval" returns to planning** to ask the user (see [Approval](#approval)).

## Every model call cites what it relies on

Each model call marks the parts of its output with the labels of the items it relied on (M1, H2, P3 and so on). The hub checks every label against what it supplied, as it already does for understanding. The episode then keeps three kinds of record apart:

| Record | Meaning |
| --- | --- |
| **Available** | The item was recalled or supplied |
| **Cited** | The model named it as relied on. This is the model's own account, not proof of what influenced it |
| **Linked** | Processing resolved a reference to it |

Cites cost a few tokens per call and no new call. They feed the observer (which memory shaped what the assistant did, and so which one a correction puts in question), salience (memories recalled often but never cited can fade, except preferences and constraints such as an allergy, which never fade on citation alone), explanations ("why did you pick that?") and the recall hook's rules below. No safety rule depends on cites alone.

## Context rules

The exact list of what each phase sees is left to build time. These rules are fixed:

1. **A call that can choose actions never reads raw outside content.** Outside content passes through exactly one of two readers when it enters: **understanding** for an activation's input (an email, a notification, speech) and **digesting** for a read's result (a web page, a document). Neither can choose actions. Everything else, including planning, closing and recall's excerpts, sees outside content only as understanding's record or digested evidence. A recalled episode about an email shows its understanding, not the email body. Anything derived from outside content keeps that mark as it travels. The two readers reduce injection; the authority rules below are what stop it.
2. **Outside content decides whether, never what, where or to whom.** A condition the user set ("if the weekend is dry") may be checked against outside content, such as a forecast. An action's destination, recipient, counterparty and amounts must come from the user's own input, the user's memories, or the story's current approval. The hub checks this by rule, from the labels on each value, without needing to know what the model "used". Outside content may **suggest** a destination or amount, such as a booking site found in a search, but only as a question to the user that shows it plainly ("book through campsitesnow.com, $42?"). Once approved, it is part of the approval's limits.
3. **Context is provided by the hub.** Phases do not fetch their own context; the hub assembles it from the episode, the stories and the stores.

**Windows keep the user's own exchanges apart from events,** so a night of emails cannot push the user's question out of short-term memory, and strangers' words are not read as what the user just said.

Ideas for planning's context, not decided: the capabilities (filtered when there are many), a summary of the current approvals, conduct preferences, recalled procedures.

**Why understanding and planning stay separate calls:** different trust (planning can choose actions, understanding cannot), the recall hook needs understanding's result before a plan exists, a standalone understanding record is worth keeping, and each call does better at one judgment. A fast path that merges them for trivial activations is possible later.

## How many model calls

A judgment is split into its own call only for one of these reasons: it is a different judgment, it runs under different trust, it loops, or it is often skipped. Minimizing latency matters more than minimizing call count, so parallel calls are fine.

| Activation | Calls |
| --- | --- |
| "What time is it?" | 2: understanding, planning (which composes the reply). Delivery is an action, not a call |
| "Tell me a joke" | 2, the same shape |
| "Compare the campsites near Miller's Pond" | About 5: understanding, planning (reads), digesting (in parallel per page), planning again (composes the comparison) |
| An ordinary email that joins no story and needs nothing | 1: understanding. Planning is skipped by rule |

The first stress test noted: "thanks!" still takes about 3–5 s, a web lookup about 7–9 s (so the holding-reply question matters), closing spends a call just to say "Sent", and digesting runs once per search snippet. The last two are candidates for rule-based skips.

## Stories

**A story is the episodes that belong together**, such as planning and booking a camping trip over several days. It is memory of what happened, not a record of work to do. It is what lets a later episode find an earlier one: the "never mind" that must reach the Saturday booking, the "yes" that must find its question, the landlord's email that must reach "tell me when the landlord replies". It is also what the observer needs to see an experience with its context.

**Links say how an episode relates:**

| Link | Meaning |
| --- | --- |
| **starts** | Begins the story |
| **continues** | Carries it on |
| **answers** | Answers a question the story asked |
| **concerns** | Bears on it without changing it, such as "thanks!" or a related email |
| **changes** | Changes the outcome ("actually make it Sunday") |
| **cancels** | Calls it off |
| **approves** | The user's yes to a question the story asked, carrying the question's limits |
| **spends** | An effect that used an approval |

**One episode can belong to several stories.** A dietary preference can bear on several dinner discussions without merging them.

**Who links:**

- **By rule, where the connection is mechanical:** an answer to a question in the channel window, a timer or watch firing into its story, a takeover, and the effects of the story's own actions, written durably the moment they happen. These links are facts and never move.
- **By understanding, where it takes judgment:** "we're staying home this weekend" relating to the camping story. These links are interpretations. If nothing finds the story, the episode is not linked, and a "yes" with nothing to attach to gets "yes to what?".

**Links made by judgment can move**, as a person finds out they misunderstood. A later understanding, the observer, consolidation or the user ("no, that was about the other trip") can move one. Each story has two layers:

- **The clean view:** the current membership and links, which the phases read.
- **An append-only change log:** one line per change ("episode 41 added as cancels, by understanding"; "episode 41 moved to the Lakeview story, by the user"), with who and when. Nothing in it is edited. The observer and consolidation read it (repeated misunderstandings are a learning signal), and it answers "why did you think I cancelled?".

A move never undoes what already happened. If an action relied on a link that later moved, the story keeps a one-line note beside the action.

**Timers and watches point at the story,** so when the Saturday timer fires it reads the whole story, including a later "never mind". Before a timer or watch acts with no one present, it also checks the user's recent episodes for anything relating to its story, as a person asks "anything changed since?" before acting on an old instruction.

**"What are you working on for me?"** lists the open stories and their pending timers and watches. A general to-do list may still be added later; it is not needed now.

## Approval

**Approval covers the end result, not each step.** The question shown to the user is generated from the outcome and its limits ("book a campsite near Miller's Pond this weekend, under $50"), so what the user saw and what is checked cannot differ. Inside those limits, planning is free to choose the steps. Authorizing checks **by rule** that each action stays inside the approved limits (the date, the cost, the destination, who is affected), never by model judgment. Anything outside the limits needs a new approval.

**The current approval is a view of the story, computed by rule:** the latest *approves* link with no *spends*, *changes* or *cancels* after it, and not expired. If there is none, anything that would act asks the user.

| Episode | Link | Current approval |
| --- | --- | --- |
| "Book Riverside Saturday if dry" → question shown | starts | none |
| "yes" | approves (Riverside, Sat, ≤$45, <30% rain) | yes |
| "actually make it Sunday" | changes | none: asks again for Sunday |
| "yes" | approves (Riverside, Sun, ≤$45, <30% rain) | yes |
| Timer fires, forecast dry, booking made | spends | none: nothing can book again |

A timer firing twice, a re-fire after a crash, or two devices both saying yes all find the approval already spent. A change the user states themselves ("make it Sunday") still asks, because it leaves the price and site unconfirmed.

**Moves are asymmetric.** A link move that removes an approval (a *cancels* found to belong here after all) is free. A move that would bring one back (a *cancels* found to belong to another story) needs the user's confirmation, so a mistaken or injected re-link can never silently re-arm an action the user stopped.

**Asking ends processing.** Planning delivers the question and processing ends. The answer is a new activation linked into the story as *answers* or *approves*.

**Only the user's own input approves.** An email that says "yes, go ahead" is outside content, not an approval.

**An ignored question fades,** as it would for a person. Approvals expire.

## Examples walked through

**What time is it.** Recall finds nothing relevant. Understanding: a question about now. Planning composes from the sense of now, no actions. Authorizing clears delivery; acting delivers.

**Compare the campsites near Miller's Pond.** Recall brings the user's camping preferences and the trip goal. Understanding links the request into the trip's story. Planning asks for reads: search, then the campsite pages, each with its question. Acting runs them in parallel; digesting turns each page into evidence. The recall hook, set off by the evidence, may add a remembered bad experience at one site. Planning waits for it, runs again and composes the comparison.

**Book it if the weekend is dry.** See the table under [Approval](#approval). Planning asks for approval of the outcome with its limits and sets a timer pointing at the story. When the timer fires, it checks the user's recent episodes for anything new, planning reads the story and plans the weather read and the booking, and authorizing checks the story's current approval. The forecast decides *whether*; the site, date and price come from the approval. Closing verifies and composes the report, delivered on a channel that reaches the user.

**The Riverside notice.** An event activation: understanding links it into the trip's story as *concerns*, and planning notifies the user. See the [Riverside example](https://github.com/leonapivato/ai-assistant/wiki/Riverside-example).

**Dinner booking fails.** Acting's booking fails; the failure is recorded as an effect and sets off the recall hook. Planning runs again with the failure and either tries another option, asks the user, or reports. If the outcome is **unknown** instead (the request timed out after sending), nothing books the same thing until a read checks whether the first booking went through, or the user is asked. The unknown effect is durable and in the in-progress view, so another activation is blocked too.

**"Book Riverside for Saturday", then "actually Sunday" two seconds later.** The first activation reaches the point before booking. The second input has already arrived but is not yet understood, so the first waits for it (about a second). Its understanding links "actually Sunday" into the same story as *changes*, so it takes over: the first stops before acting and sends nothing, and the second's planning sees the first one's plan and asks to confirm Sunday.

**"Book Nopa at 7", then "thanks!" a second later.** "Thanks!" links as *concerns*, which does not take over. The booking goes ahead.

**"Tell me when the landlord replies."** Planning sets a watch on emails from the landlord, pointing at the story. When the email arrives, the watch links it into the story by rule, and planning notifies the user.

## Channels

Every channel brings an activation like any other. Each channel declares what a finished activation owes:

| Channel | What processing owes | Limits |
| --- | --- | --- |
| Conversation | A reply on the same channel | None |
| Spoken | A spoken reply | Nothing private said aloud |
| Event (an email arrived, a calendar change) | Nothing; may notify | Its content is outside content: it decides whether, never what, where or to whom |
| Timer | Whatever its story's plan calls for | Acts only under the story's current approval |
| Future sensor channels | Declared per channel | Declared per channel |

**Events have a cheaper path.** Understanding always runs, because it is the reader that sees the raw content. If it links the event to no story and finds nothing that needs the user, planning is skipped by rule.

The current informational-events channel was mostly for testing. It will be replaced or changed to match this; the "an informational event leads to no action at all" rule is not needed, because only the user's input carries authority.

Asking the user or notifying them happens on a channel that reaches the user, which may not be the one the activation came on.

## Memory commands

A command about the assistant's own memory, such as "forget that" or a guard on who may see something, goes through understanding and planning and is carried out as a tool call in acting. How a forget covers copies already recalled into episodes (one idea: redact forgotten items when episodes are read) and how guards apply at delivery are left to the design of those phases.

## Limits no path can cross

**Some orders are fixed.** Nothing acts in the world before permission covers it, and nothing is reported as done beyond what the evidence shows.

**Two deadlines.** After the **start deadline** no new action begins. The later **finish deadline** leaves time for running actions to finish, for closing and for the reply. An action already running is not stopped halfway.

**An unknown outcome is never treated as a failure.** When acting cannot tell whether an action happened, nothing retries it or does the same thing another way until a read checks what happened or the user is asked.

**Effects and timers are durable.** The effect of an action in the world is written to the story the moment it happens, not when the episode is recorded, so a crash cannot lose the only record that a booking was made. Timers and watches survive a restart.

**Processing always ends.** It has a limit on how many phases it runs. It stops when no progress is made: the same plan twice, or a set number of rounds without a new result. A retry after a transient failure does not count. A failed delivery is retried once, then processing ends. Work that owes nothing ends when the plan has no actions. However it ends, the episode is recorded.

**An owed reply is never silently dropped.** When processing cannot finish on a channel that owes a reply, the controller delivers a fixed message with no model call: "I couldn't finish that", followed by any effects that did happen, listed from the record. An activation that was taken over sends nothing; its successor replies.

**A timer or watch that cannot finish** re-arms once, then notifies the user.

**Some activations give understanding nothing to read,** such as speech that could not be transcribed. The episode records it.

## The recall hook

The hook runs in parallel with the phases. It is set off by a new understanding version, read results, effects (failures included) and evidence. Recall's own additions never set it off.

It has two outcomes:

- **A quiet add.** New memories join the episode; the next planning round sees them.
- **A contest.** Understanding is marked out of date and runs again.

A found item **contests** a reference only when all of these hold:

1. **It is new since that understanding version was built.** If understanding already saw it and still chose something else, it cannot contest again. This makes the rule settle.
2. **The reference was not settled from the user's own recent words.** A reference settled from what the user just said stands, because it beats an old memory. A reference settled from an event, such as an email, can be contested, so an email cannot plant "Ana".
3. **Its similarity score is close to or above the chosen referent's.** The score decides; it is never recorded as evidence.
4. **Once a plan exists, the plan cited that reference.** A better match for "mom", mentioned in passing, does not restart a campsite booking that never relied on her.

A reference understanding could not place, plus a candidate from the hook that is new and scores well enough, also reruns understanding.

**After an action in the world,** a contest on a reference the action cited does not rerun anything. It becomes a note for closing ("the invite went to Ana from work; Ana your cousin was also a close match"), and nothing is redone on its own. Reads do not count here.

**At the rerun limit,** a contest becomes an unresolved matter, so planning sees it and decides.

**Contests are recorded** (fired, dropped or noted). When the same two memories keep contesting, such as two people named Ana, the observer or consolidation can learn what tells them apart, or ask the user once.

The hook has limits on its runs and on the reruns it causes per activation.

## Two activations at once

**Activations still in progress are visible** on every channel, spoken included: their input, understanding and effects so far, marked as in progress. A newer activation's understanding can link to one, just as it links to a recent episode.

**Before an action in the world, wait once.** The activation takes a snapshot of the user's inputs that have already arrived but are not understood yet, and waits only for those. Input arriving later never counts, and events and timers never count, so continued talk or a busy channel cannot hold an action up. The wait is at most one understanding call and usually none. Reads and replies do not wait.

**A newer input from the user takes over only when it changes or cancels the older work in the same story.** The older activation stops before acting and sends nothing, and the newer one's planning sees its plan and chooses what to keep. An input that only concerns the work ("thanks!") takes nothing over.

**The user's input outranks timers and events.** They never take over a user's activation; if they touch the same thing, they wait.

**Concurrent actions lock on the thing being acted on,** such as the booking or the message to Ana. The lock is narrow and taken just before acting. After taking it, a rule checks the in-progress view and the story for anything done to that thing since the plan was built, including an unknown outcome. If there is anything, planning runs again.

**Duplicates.** The hub merges mechanical duplicates, such as one utterance heard by two sensors. Understanding relates semantic ones.

**An action already running is not stopped halfway.** "Cancel that" after it becomes a new action, such as cancelling the booking.

## Parallelism

Work runs in parallel within phases: reads, recall's searches, independent actions, digesting per result. Running phases speculatively ahead of their inputs is a later optimization.

## One activation, not one goal

**The controller runs one activation's processing.** Work that spans activations lives in stories, with timers and watches pointing at them. Each activation gets its own processing, which reads its stories and may continue the work, instead of one long run carrying it from start to finish.

## Open questions

- A holding reply ("looking into it") while a long activation works.
- Whether a preference can authorize an action: deferred by the owner.
- Known versus uncertain failures beyond the unknown outcome above: not a design-level question for now.
- Forgetting copies already in episodes, and audience rules at delivery: left to the design of those phases.
- Text the user pastes is their input but not their words: understanding should mark it as quoted. Left to the phase design.
- The numbers: deadlines, phase limit, hook runs, reruns, recall result bounds, the score margin, the no-progress round count, how long an approval lasts.
- How a failing phase is reported, beyond the fixed default and the fixed message.
- How a story is stored, and when one counts as open or finished.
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
| [Outside-content lineage](https://github.com/leonapivato/ai-assistant/wiki/Outside-content-lineage) | The built rule that outside content can never change a call's destination, which "whether, never what, where or to whom" extends. |

<details>
<summary>Sources and verification</summary>

Checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-26. The source code is unchanged at [d2c25133](https://github.com/leonapivato/ai-assistant/commit/d2c25133).

- Everything on this page about the controller, the phases after understanding, recall, the hook, cites, stories, approval, channels, timers and watches, concurrency, deadlines and parallelism: **Direction, not ratified** (owner, 2026-09-26, revised 2026-09-27 after two six-angle scenario stress tests).
- What is built: the engine runs a fixed order of stages: routing, understanding, goal association and planning on a conversation, and the event summary on an event ([ADR-0276](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0276-an-activation-is-understood-before-it-is-associated-and-the-understanding-is-retained-with-its-episode.md) §5, [engine](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/orchestration/engine.py#L11861)). The planned code name is `ActivationController` in `orchestration/`, next to the `*Stage` classes.
- Wording: a **phase** is a part of an activation's processing, named by its job rather than numbered. The code's unit is a **stage** (`UnderstandingStage` and the other `*Stage` classes); some stages are no phase, such as routing and the background stages for consolidation, observation and ingestion (owner, 2026-09-26).
- The direction would supersede, once ratified:
  - [ADR-0249](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0249-the-goal-carries-its-interpretation-the-attempt-carries-the-phase-and-the-planner-returns-its-understanding.md) §6's rule that an attempt's phase "advances in that order and never moves backwards".
  - ADR-0276 §1's exclusion of long-term memory from understanding.
  - [ADR-0274](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0274-channel-input-and-reply-contract.md) §7's informational-event processing, which takes no action; events become activations like any other.
  - Routing of memory commands before understanding (ADR-0276 §5), which becomes tool calls.
  - [ADR-0148](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0148-an-egress-call-is-authorised-as-one-whole-and-nothing-in-it-moves-after-the-ruling.md)'s binding of an approval to one exact call, and the Permission page's "the answer path resumes the recorded call": approval covers an outcome with limits a rule checks.
  - [ADR-0244](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0244-a-confirm-on-a-search-parks-as-a-durable-question-and-the-answer-runs-that-exact-read-once.md)'s parked question as its own durable record: the question lives in its story.
- What the direction relies on, as built:
  - ADR-0249 §6's writer clause: orchestration stamps the phase and no model output writes it.
  - [ADR-0275](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0275-an-episode-records-one-activation-after-processing-ends.md) §8: an episode is recorded once processing ends and never changes; this is why effects are written durably to the story as they happen, and why story links, not episodes, are what move.
  - ADR-0276 §7: a new understanding is added as a version.
  - [ADR-0251](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0251-an-attempt-investigates-in-bounded-rounds-over-typed-read-outcomes-and-keeps-a-reserve-to-answer-with.md): the nearest built bound on investigation rounds, and its reserve to answer with.
  - [ADR-0192](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0192-an-authorisation-is-spent-by-the-act-it-authorises-and-the-trail-gains-an-invocation-row.md): an authorisation is spent by the act it authorises (carried forward as the *spends* link), and its indeterminate outcome, the built form of "unknown".
  - [Outside-content lineage](https://github.com/leonapivato/ai-assistant/wiki/Outside-content-lineage): "Outside content can never change a call's destination", extended to what, where and to whom, and carried through understanding and digesting.
- Stories, cites and the available / cited / linked distinction follow [#2528](https://github.com/leonapivato/ai-assistant/issues/2528), the design issue of the blocked observation milestone ("a story may span several episodes"), whose prerequisite is phase information in episodes.
- New referent kinds for recalled items, story links and cites change `ActivationUnderstanding` (ADR-0276 §2) and need an ADR.

</details>
