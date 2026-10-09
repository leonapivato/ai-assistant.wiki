[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → **Controller**

## What is the controller?

Handling an [activation](https://github.com/leonapivato/ai-assistant/wiki/Activations) takes several separate jobs, each done by a **phase**. The **controller** is the part of the hub that decides which phase runs next and whether processing is done, much like the way a human brain moves from one step of reacting to the next without deliberating. It does none of the work itself, and it decides by fixed rules, never by a model.

![An activation arrives on a channel and goes to the controller, which asks by fixed rules, with no model, whether a phase is due. It runs the phase that is due: recall, understanding, planning, authorizing, acting or digesting. The phase adds what it found to the episode, everything the activation holds so far, and the rules read the episode to choose again. When nothing is due, processing ends and the episode is recorded.](images/controller-loop.svg)

## How it decides

The controller decides only **whether** a phase runs. **What** a phase is given is assembled by the hub, and **how** it does its job belongs to the phase.

- **Models propose, rules decide.** Every choice is a fixed rule that reads what the phases produced, so the controller is predictable, each choice can be explained, and nothing written inside an activation can steer it. Where a choice needs judgment, a phase makes that judgment and the rule reads its outcome.
- **The first rule that applies decides.** The rules are checked in a fixed order. The last one, "nothing is due", always applies, so the controller always has an answer.
- **Rules read decisions, not history.** A rule asks whether a decision a phase makes is still missing, not whether the phase has run. A decision that came to nothing, such as a search that found nothing, is still a decision, so a later rule that makes a phase due again changes nothing else.
- **It only reads.** The controller reads and writes no stores of its own; everything it decides on is what the phases have added to the episode.
- **A fixed default on failure.** A phase that fails or runs out of time has a fixed default, so a broken model call never leaves the controller to guess. For most phases the default ends processing; a phase whose result can be missing without harm, such as [recall](https://github.com/leonapivato/ai-assistant/wiki/Recall), records its failure and processing goes on.

## What makes a phase due

The controller runs whatever is due, so it can skip a phase with nothing to do, run one again, or go back when a later phase learns something that changes an earlier result. Each run of a phase is one short step, such as one planning round, one digest or one action, never a loop inside a phase, so the controller decides every further round.

| When the episode gains | What becomes due |
| --- | --- |
| A newly arrived activation | [Recall](https://github.com/leonapivato/ai-assistant/wiki/Recall), with the activation's words |
| Input that nothing understands yet | [Understanding](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) |
| An understanding recall has not yet searched with | [Recall](https://github.com/leonapivato/ai-assistant/wiki/Recall), with what understanding found |
| A new understanding version, searched with | [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) starts over |
| A plan with an action to take | [Authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing), then [acting](https://github.com/leonapivato/ai-assistant/wiki/Acting) |
| A result carrying outside text | [Digesting](https://github.com/leonapivato/ai-assistant/wiki/Digesting) |
| A result or evidence, a call that failed or came back unknown, or a round marked as needing another once its calls finish | The next planning round, which writes the report when nothing is left to do |

Planning always runs once understanding is done; deciding that nothing is due is planning's own judgment.

## What it records

The episode keeps each phase the controller ran, the rule that made it due and how it ended: **done**, **failed** or **timed out**. It always closes with exactly one **end entry** saying why processing ended: nothing was due, a phase failed or ran out of time, processing was stopped or interrupted, or a limit was reached. Nothing is left out to carry meaning, so the record alone explains every choice.

## It always ends

| Guard | What it does |
| --- | --- |
| **Phase limit** | There is a limit on phases, and processing ends when no progress is made. |
| **Start deadline** | After it, no new action begins. |
| **Finish deadline** | Comes later, leaving room for running actions and the report. |
| **Stop** | When the user stops an activation, no phase starts after it and no new action happens; a phase already running finishes, and the end entry records the stop. A stopped activation writes nothing more into the place it came from. |
| **Interruption** | When processing is cut off from outside, such as by a restart, the end entry records it. |
| **Fixed message** | Failure is never silent: when processing cannot finish where a reply is expected, a fixed *couldn't finish* message is written into the place the input came from, without a model call, listing any effects that did happen. |

## What it covers

- **One activation.** The controller takes one [activation](https://github.com/leonapivato/ai-assistant/wiki/Activations) from admission until its episode is recorded. Work that spans activations belongs to [stories](https://github.com/leonapivato/ai-assistant/wiki/Stories), and activations that overlap are covered in [Concurrent activations](https://github.com/leonapivato/ai-assistant/wiki/Concurrent-activations).
- **The edges are outside it.** Checks made before an activation is admitted, and turning speech or other signals into text and back, belong to the hub and the [channel](https://github.com/leonapivato/ai-assistant/wiki/Channels), not to the controller.

## Example

The user asks to book Riverside for Saturday if the weekend is dry.

| Step | Why it is due |
| --- | --- |
| 1. Recall | The activation has just arrived. |
| 2. Understanding | Nothing understands the input yet. |
| 3. Recall | Recall has not yet searched with what understanding found, such as "Riverside". |
| 4. Planning | Understanding has recorded a version that recall has searched with. The plan asks the user to confirm the site, the date, the price and how "dry" will be checked. |
| 5. Authorizing, then acting | The plan has an action to take: writing the question into the conversation. |
| End | Nothing is due, so processing ends. |

When the user's yes arrives, it is a new activation, and the same rules take it through again.

## Explore deeper

**The phases**

| Page | What you'll understand |
| --- | --- |
| [Recall](https://github.com/leonapivato/ai-assistant/wiki/Recall) | How long-term memories are brought to hand. |
| [Understanding an activation](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) | How the hub works out what an activation is. |
| [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) | How the assistant decides what to do, in rounds. |
| [Authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) | Who grants authority, and how each action is checked before it runs. |
| [Acting](https://github.com/leonapivato/ai-assistant/wiki/Acting) | How authorized actions run, and how their results are recorded. |
| [Digesting](https://github.com/leonapivato/ai-assistant/wiki/Digesting) | How outside content a read brought back becomes evidence. |

**Around the phases**

| Page | What you'll understand |
| --- | --- |
| [Model calls](https://github.com/leonapivato/ai-assistant/wiki/Model-calls) | What a model call may read, what it cites, and how many are made. |
| [Concurrent activations](https://github.com/leonapivato/ai-assistant/wiki/Concurrent-activations) | What happens when two activations overlap. |
| [Riverside example](https://github.com/leonapivato/ai-assistant/wiki/Riverside-example) | One situation followed across the phases. |

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Episodes](https://github.com/leonapivato/ai-assistant/wiki/Episodes) | The assistant's experience of an activation, which the phases add to as they run. |
| [Stories](https://github.com/leonapivato/ai-assistant/wiki/Stories) | Which experiences belong to the same matter across activations, and what the assistant keeps about it. |
| [Activations](https://github.com/leonapivato/ai-assistant/wiki/Activations) | What an activation is made of. |
| [Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels) | The media activations arrive on and output leaves by, and what each declares. |

<details>
<summary>Sources and verification</summary>

Checked against [7835d82a](https://github.com/leonapivato/ai-assistant/commit/7835d82a) on 2026-09-28; the stop, the fixed message and the 2026-10-05 changes against [8fe54b36](https://github.com/leonapivato/ai-assistant/commit/8fe54b36) on 2026-10-05.

- **Built**, [ADR-0280](https://github.com/leonapivato/ai-assistant/blob/7835d82a/docs/adr/0280-an-activation-controller-runs-the-stages-by-rules-and-records-every-choice-with-the-episode.md) (M38): `ActivationController` ([`controller.py`](https://github.com/leonapivato/ai-assistant/blob/7835d82a/src/ai_assistant/orchestration/controller.py)) calls no model and makes no store read or write of its own (§3); its rules are evaluated in a fixed order, the first that answers decides and `nothing_due` is last and always answers (§3, §4); rules read decisions, and a decision that came to nothing is still present (§3); outcomes are `done`, `failed` and `timed_out`, and the fixed default ends the pass and re-raises (§5); the record keeps each stage, its rule and its outcome, and closes with exactly one end entry, `interrupted` included, and no meaning is carried by an absent entry (§5, §6); only channel activations go through it, `resume` keeps its own path, and checks before admission and speech at the channel's edge stay outside (§1, §2). Its units are stages, today's (routing, recall, understanding, goal association, the turn loop, driving a step, composing, the event summary), and a stage may or may not map one to one onto a phase; ADR-0280 §1 says of today's stages that they "do not map one to one". A separate once-per-pass guard ends a repeat with `stage_repeated`; the phase limit and no-progress end are meant to replace it (§4). The record is bounded, keeping the end entry (§6).
- **Built**, [ADR-0281](https://github.com/leonapivato/ai-assistant/blob/7835d82a/docs/adr/0281-recall-runs-before-understanding-and-understanding-reads-what-it-found.md) (M39): recall is due first by a rule, and it is failure-tolerant: a store failure or its own budget running out is recorded and the pass continues to understanding (§2, §5).
- **Direction, not ratified** (owner, 2026-09-26 to 2026-09-28, refined through three rounds of scenario stress tests): phases as the controller's units; readiness beyond today's stages, going back included, and the rows of the due table after understanding;  the phase limit, no-progress end and the two deadlines; the fixed message, where ADR-0280 today re-raises and delivers none; whether, what and how as the split between the controller, the hub and the phases ([#2576](https://github.com/leonapivato/ai-assistant/issues/2576)). The controller is the chooser only (owner, 2026-09-28); the phases, authority, concurrency and model calls each have their own page.
- Planning always running after understanding, with no rule skipping it for outside content: **Direction, not ratified** (owner, 2026-10-07; deciding that nothing is due is planning's judgment, and the saving is an optimization a kind's push filter or a cheaper model can make later).
- A new round only for a result, a failed or unknown call, or a round's mark that another is needed, so a round that only writes a note or succeeds with nothing to follow ends the activation: **Direction, not ratified** (owner, 2026-10-08).
- **Direction, not ratified** (owner, 2026-10-05, the phases' pass 0): recall runs twice in sequence, before understanding with the activation's words and after it with what understanding found, and planning may search memory itself; the earlier direction of recall running again on everything new, recall contesting a reference, planning and closing waiting for a pending recall run, and the hook running alongside the phases ([#2591](https://github.com/leonapivato/ai-assistant/issues/2591)) is set aside until use shows wrong references slipping through. Closing is no longer a phase: planning's last round writes the report. Each run of a phase is one short step, never a loop inside a phase, so a stop lands after the current step.
- **Ratified, not built**, [ADR-0293](https://github.com/leonapivato/ai-assistant/blob/8fe54b36/docs/adr/0293-the-hubs-chat-is-a-hosted-medium-and-a-conversation-keeps-its-own-transcript.md) §10: the fixed *couldn't finish* message is written into the conversation the input came from, listing effects; the conversation's adapter writes it today for a pass that ends without a reply (**Built** for the chat, `orchestration/chat.py`), and the phases are to write it themselves.
- **Built**, [ADR-0295](https://github.com/leonapivato/ai-assistant/blob/8fe54b36/docs/adr/0295-stopping-an-activation-is-a-command-that-starts-nothing-new-and-cuts-off-nothing-already-sent.md) and [ADR-0297](https://github.com/leonapivato/ai-assistant/blob/8fe54b36/docs/adr/0297-a-stop-is-marked-on-the-activation-and-recorded-where-claims-are-decided.md) §4: the controller reads the stop mark before its rules and after each stage, starts no stage once it is set, ends the pass with `ControllerRule.STOPPED`, cancels nothing running, and a stopped pass writes nothing into its conversation; no claim lands once the stop is recorded (§2).
- The direction would supersede, once ratified: [ADR-0249](https://github.com/leonapivato/ai-assistant/blob/851200b5/docs/adr/0249-the-goal-carries-its-interpretation-the-attempt-carries-the-phase-and-the-planner-returns-its-understanding.md) §6's rule that an attempt's phase "advances in that order and never moves backwards"; ADR-0276 §1's exclusion of long-term memory from understanding; [ADR-0274](https://github.com/leonapivato/ai-assistant/blob/851200b5/docs/adr/0274-channel-input-and-reply-contract.md) §7's informational-event processing, since events become activations like any other; routing of memory commands before understanding (ADR-0276 §5), which become understanding, planning and tool calls. Supersessions about authority are on Authorizing.
- What the direction relies on, as built: ADR-0249 §6's writer clause (orchestration stamps the phase and no model output writes it); [ADR-0275](https://github.com/leonapivato/ai-assistant/blob/851200b5/docs/adr/0275-an-episode-records-one-activation-after-processing-ends.md) §8 (an episode is recorded once processing ends and never changes); ADR-0276 §7 (a new understanding is added as a version); [ADR-0251](https://github.com/leonapivato/ai-assistant/blob/851200b5/docs/adr/0251-an-attempt-investigates-in-bounded-rounds-over-typed-read-outcomes-and-keeps-a-reserve-to-answer-with.md), the nearest built bound on rounds.
- Open: the numbers (deadlines, phase limit, no-progress rounds) on [#2589](https://github.com/leonapivato/ai-assistant/issues/2589); endings on [#2588](https://github.com/leonapivato/ai-assistant/issues/2588); recall needing a stage that runs alongside the others on [#2591](https://github.com/leonapivato/ai-assistant/issues/2591); one shared working set for every channel kind and decisions held as values on [#2598](https://github.com/leonapivato/ai-assistant/issues/2598).

</details>
