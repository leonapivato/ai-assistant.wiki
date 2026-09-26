[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Activations](https://github.com/leonapivato/ai-assistant/wiki/Activations) → [Processing an activation](https://github.com/leonapivato/ai-assistant/wiki/Processing-an-activation) → **Understanding an activation**

## How does the assistant understand an activation?

The assistant reads the activation alongside context it already has at hand, much as a human uses context clues to make sense of a remark, from what is said to who is saying it. It answers the question *what is this activation?* and passes that understanding to the [next phase](https://github.com/leonapivato/ai-assistant/wiki/Processing-an-activation). What it cannot settle, it records as unresolved, and later phases decide whether to ask the user or work it out.

![The activation and five kinds of context feed understanding. The context is the channel window, the episode window, the user's point of view, a sense of now, and a user profile built by consolidation. The last three arrive on dashed arrows labelled not built. Understanding produces the activation understanding, which is kept with the episode, and its hand-off to later processing is dashed and labelled not built.](images/understanding-inputs.svg)

## What it reads

Understanding reads the activation alongside three kinds of context, which are short-term memory, a sense of now and a picture of who the user is. The assistant already has all of them at hand. It does not search for them.

| Context | What it holds |
| --- | --- |
| [Channel window](https://github.com/leonapivato/ai-assistant/wiki/Channel-window) | The recent context the activation's channel supplies. |
| [Episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window) | What the assistant has been doing lately, across every channel. |
| [User's point of view](https://github.com/leonapivato/ai-assistant/wiki/User-point-of-view) | What the user is doing, and where. |
| [Sense of now](https://github.com/leonapivato/ai-assistant/wiki/Sense-of-now) | The current time. |
| [User profile](https://github.com/leonapivato/ai-assistant/wiki/User-profile) | Who the user is, built by consolidation. |

## How it understands

Understanding is a quick first reading, much like a human's first impression of what a remark is about before thinking it through. It reads everything once and looks nothing up. Deeper work belongs to later phases.

1. **Lay it out.** The activation and its context are set out as material to read, each piece marked with where it came from. The marks say which channel it arrived on, when, and whether the user said it or a source reported it. An earlier episode's understanding is marked as what the assistant *understood then*, never as something established. The marks come from the records, never from the text, so a message that claims to come from the user gains nothing by saying so. Nothing in the material is treated as an instruction.
2. **Read it once.** A language model reads the material and writes the understanding, covering the meaning, what each phrase refers to, how the activation connects to what came before, and what is unclear. For each reading it points at the pieces of context it rests on.
3. **Check what it points at.** The hub checks each thing the model pointed at against what it was actually shown. An answer in the wrong shape, or one that points at something it was never shown, gets one chance to be corrected. A pointer that still does not match is dropped, and the reading it supported is recorded as the assistant's own inference rather than as grounded. The number of dropped pointers is kept with the understanding.
4. **Record it.** Each valid pointer is stored as a reference to the real item together with a short excerpt of it, so the understanding still makes sense later, even if that item is gone.

## What it produces

| Part | Meaning |
| --- | --- |
| **Meaning** | What the input communicates. One input can ask, answer, correct, instruct and report at once, and restrictions and conditions are part of its meaning. |
| **References** | Phrases in the input that point at something, and what in the windows each one points at, where the windows support it. |
| **Relationships** | How the input connects to earlier exchanges or reports, each with its ground. There is no required parent task. |
| **Grounds** | What each reading rests on, which is **stated** (the input says it), **supplied** (a named item in a window says it) or **inferred** (the assistant's own judgment). |
| **Unresolved matters** | What remains unclear, and **why it matters**. |

An unresolved matter says what is unclear. It does not say how to settle it, so it carries no lookup, no clarifying question and no decision to proceed or stop. An understanding full of unresolved matters is a successful one. Finding an input unclear is what this step is for.

## What understanding does not do

**Understanding describes the input; it does not decide what the input is for.** It sees no goal and no plan, and it does not search long-term memory. The profile is a fixed picture, not a search. It does not look anything up, does not choose a task, does not ask the user anything and does not authorize anything. Deciding what to do with an understood activation belongs to later processing.

Storage is not continuity either. An input the context cannot place is recorded as one the assistant cannot place. It is not attached to an old conversation that happens to share a word, and the gap is not filled by searching older history.

## Provisional and kept

The understanding is the assistant's reading, not a fact. Later processing may find a reference was wrong or an apparent certainty was not, so the design holds a **history of versions**. Each version is one reading as it was handed on. Versions are written with the episode once the activation ends and are never rewritten afterwards. A later activation gets its own understanding and does not correct an earlier episode's.

The owner can read every kept version back with `assistant episode`.

## When there is no understanding

Every episode says either what was understood or why nothing was, and never both.

| Recorded as | When |
| --- | --- |
| **routed** | The input was a direct command about the assistant's own memory, such as asking it to forget something, handled before understanding. |
| **no text** | Speech produced no words, or could not be transcribed. |
| **no input** | The activation resumed earlier work and brought no new input. |
| **failed** | The model could not produce a usable understanding. The activation fails; no understanding is guessed. |
| **not reached** | Processing ended before understanding began, because it was cancelled, ran out of time or failed earlier. |

## Example

A conversation has been planning a two-night camping trip to Riverside with the kids. Later, on a separate channel, a notice arrives saying *"Riverside campground is closed until further notice because of flooding on the access road."*

The notice's channel supplies no context, but the episode window holds the camping conversation. Understanding records the notice's meaning as a closure report. It relates the notice to the planned trip and marks that link as **inferred**, since it rests only on the name. It leaves three things unresolved, namely whether it is the same Riverside, whether "until further notice" overlaps the trip dates, and the fact that the notice is a third-party report rather than something the user said. It does not cancel the trip, suggest another campsite, or ask the user anything.

The same three words, "Riverside is closed", typed into a new conversation with nothing recent to connect them to, are understood as a statement about something unknown, with its referent unresolved.

## Explore deeper

| Page | What you'll understand |
| --- | --- |
| [Channel window](https://github.com/leonapivato/ai-assistant/wiki/Channel-window) | The recent context an activation's channel supplies. |
| [Episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window) | The assistant's recent episodes, across every channel. |
| [User's point of view](https://github.com/leonapivato/ai-assistant/wiki/User-point-of-view) | What the user is doing and where they are. |
| [Sense of now](https://github.com/leonapivato/ai-assistant/wiki/Sense-of-now) | The current time and its coarse shape. |
| [User profile](https://github.com/leonapivato/ai-assistant/wiki/User-profile) | The compact picture of who the user is, built by consolidation. |

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels) | Where the input and its channel context come from. |
| [Understanding the request](https://github.com/leonapivato/ai-assistant/wiki/Understanding-the-request) | How goal selection and the planner's interpretation work, which later processing still runs unchanged. |

<details>
<summary>Sources and verification</summary>

Checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-26. The source code is unchanged since [8f155498](https://github.com/leonapivato/ai-assistant/commit/8f155498), the revision M37's exit run tested ([#2544](https://github.com/leonapivato/ai-assistant/issues/2544), ruled passed 2026-09-26).

- The definition, the three inputs, and nothing else read (no goal, plan, retrieved memory): **Built**. [ADR-0276](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0276-an-activation-is-understood-before-it-is-associated-and-the-understanding-is-retained-with-its-episode.md) §1, [`UnderstandingStage`](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/orchestration/understanding.py#L297).
- Channel window: **Built**, ADR-0276 §3. For a conversation it is the conversation's stored recent turns. Other channels supply their own context under the channel payload limit (ADR-0274 §8). There is no separate size cap.
- Episode window: **Built**, ADR-0276 §4. Initially the 10 most recent episodes (`UNDERSTANDING_EPISODE_LIMIT`) across all channels, with no age cut-off. The legacy model-eligibility flag is ignored, so events are included. Input and reply are each cut to 2000 characters (`UNDERSTANDING_EXCERPT_CHARS`), and the cut is disclosed. Records the user's audience rules withhold never reach the window. A spoken turn gets no episode window (ADR-0250 §15), because it is treated as heard by anyone nearby. The selection method can change by wiring a different [selector](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/orchestration/understanding.py#L200) without a new ADR.
- The same exchange in both windows is shown once: **Built**, ADR-0276 §3.
- Output parts and the three grounds: **Built**, ADR-0276 §2, [`ActivationUnderstanding`](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/core/types.py#L3398). The model cites items by temporary labels (H1…, P1…). Code resolves them into stored referents with a short excerpt. No label is kept, and a "supplied" claim that names nothing is refused by the record's type.
- Unresolved matters carry no remedy: **Built** in the model's instruction (ADR-0276 §6). **Direction, not ratified** as a system-wide rule for later phases (owner, #2544, 2026-09-21).
- Placement: **Built**, ADR-0276 §5. Understanding runs once per activation, after routing declines and before goal association. On the event path it runs before the event summary. It runs inside the activation's existing deadline ([engine](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/orchestration/engine.py#L11861)).
- Failure, one repair, and dropped citations counted and downgraded to inferred: **Built**, ADR-0276 §6.
- Version history kept with the episode: **Built** as a carrier, ADR-0276 §7. At most 8 versions (`UNDERSTANDING_VERSION_LIMIT`), keeping the first and the latest. Only version 1 is ever written today: who revises the understanding, and when, is **Direction, not ratified** (the phase redesign).
- The user's point of view: **Direction, not ratified**. It is an idea under the owner's review on [#2561](https://github.com/leonapivato/ai-assistant/issues/2561) (item 3, presence folded in). #2544 deferred user-POV short-term memory, and ADR-0276 §1 excludes it.
- Sense of now: **Direction, not ratified**, an idea under review on #2561 (item 1). The temporal core exists as `CurrentContext` (ADR-0008, [`core/types.py:5861`](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/core/types.py#L5861)). It is assembled only after goal association, and ADR-0276 §1 and §4 keep it from understanding. The calendar and email facets belong to a later phase (owner, 2026-09-26).
- Profile built by consolidation: **Direction, not ratified**, an idea under review on #2561 (item 2). ADR-0072 defines the profile as the user-stated band of the memory store. No consolidation-built profile exists, and ADR-0276 §1 excludes long-term memory from understanding.
- Later processing consuming the understanding (the dashed box): **Direction, not ratified**. This is responsibility 5 on #2544. ADR-0276 §8 wires no consumer, so goal association and the planner still read the raw input.
- Inspection with `assistant episode` and `--json`: **Built**, ADR-0276 §7.
- The example is drawn from the M37 exit run recorded on #2544 (comment of 2026-09-23). Wording is abridged, and the conversation there is the camping conversation.

</details>
