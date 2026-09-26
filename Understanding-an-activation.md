[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Activations](https://github.com/leonapivato/ai-assistant/wiki/Activations) → [Processing an activation](https://github.com/leonapivato/ai-assistant/wiki/Processing-an-activation) → **Understanding an activation**

**What does it mean for the assistant to understand an activation?**

**Understanding** is the first thing the hub does with an activation: it works out what the input means before anything decides what to do about it. It reads the input against the assistant's short-term memory, the way a human makes sense of a remark from what was just said and what just happened, and nothing older. The result, the **activation understanding**, says what the input means, what it refers to, how it relates to what was recently seen, what each reading rests on, and what is still unclear. It is provisional, and it is kept with the activation's episode.

```mermaid
flowchart LR
    I["Input"] --> U["Understanding"]
    CW["Channel window<br/>recent context on the input's channel"] --> U
    EW["Episode window<br/>the assistant's recent episodes, all channels"] --> U
    U --> R["Activation understanding<br/>meaning · references · relationships<br/>grounds · unresolved matters"]
    R --> E["Kept with the episode"]
    R -.-> L["Later processing<br/>(not yet implemented)"]
    style L stroke-dasharray: 5 5
```

## What it reads

Understanding sees exactly three things.

| Source | What it holds |
| --- | --- |
| **The input** | What arrived, much as what a human just heard or saw: the text, or the transcript of speech. |
| **The channel window** | The recent context the input's channel supplies, like the thread still in a human's ears, in the channel's order. For a conversation, its recent turns. A channel may supply nothing. |
| **The episode window** | What the assistant has been doing lately, as a human would recall it: a bounded set of its most recent episodes, across every channel: what came in, what the assistant replied, and what it understood then. |

The two windows answer different questions. The channel window is continuity **within** a channel; the episode window is continuity **across** channels, so a report arriving on one channel can be connected to a conversation on another. An exchange that appears in both windows is one exchange, shown once, not two pieces of evidence.

## What it produces

| Part | Meaning |
| --- | --- |
| **Meaning** | What the input communicates. One input can ask, answer, correct, instruct and report at once, and restrictions and conditions are part of its meaning. |
| **References** | Phrases in the input that point at something, and what in the windows each one points at, where the windows support it. |
| **Relationships** | How the input connects to earlier exchanges or reports, each with its ground. There is no required parent task. |
| **Grounds** | What each reading rests on: **stated** (the input says it), **supplied** (a named item in a window says it) or **inferred** (the assistant's own judgment). |
| **Unresolved matters** | What remains unclear, and **why it matters**. |

An unresolved matter says what is unclear. It does not say how to settle it: no lookup, no clarifying question, no decision to proceed or stop. An understanding full of unresolved matters is a successful one. Finding an input unclear is what this step is for.

## What understanding does not do

**Understanding describes the input; it does not decide what the input is for.** It sees no goal, no plan and no long-term memory. It does not look anything up, does not choose a task, does not ask the user anything and does not authorize anything. Deciding what to do with an understood activation belongs to later processing.

Storage is not continuity either. An input the windows cannot place is recorded as one the assistant cannot place. It is not attached to an old conversation that happens to share a word, and the gap is not filled by searching older history.

Everything in the windows is treated as material to read, never as instructions. Who said something comes from where it was recorded, not from what its text claims. A report from an outside source stays a report received: never something the user said, and never an instruction.

## Provisional and kept

The understanding is the assistant's reading, not a fact. Later processing may find a reference was wrong or an apparent certainty was not, so the design holds a **history of versions**. Each version is one reading as it was handed on. Versions are written with the episode once the activation ends and are never rewritten afterwards. A later activation gets its own understanding and does not correct an earlier episode's.

When the episode window shows an earlier episode, its understanding appears as what the assistant *understood then*, not as something established.

The owner can read every kept version back with `assistant episode`.

## When there is no understanding

Every episode says either what was understood or why nothing was, and never both.

| Recorded as | When |
| --- | --- |
| **routed** | The input was a direct command about the assistant's own memory, such as asking it to forget something, handled before understanding. |
| **no text** | Speech produced no words, or could not be transcribed. |
| **no input** | The activation resumed earlier work and brought no new input. |
| **failed** | The model could not produce a usable understanding. The activation fails; no understanding is guessed. |
| **not reached** | Processing ended before understanding began: cancelled, out of time, or failed earlier. |

A model that answers in the wrong shape gets one chance to correct it. A claim that cites something the model was never shown is not kept as grounded: it is recorded as the assistant's own inference, and the number of such dropped citations is kept with the version.

## Example

A conversation has been planning a two-night camping trip to Riverside with the kids. Later, on a separate channel, a notice arrives: *"Riverside campground is closed until further notice because of flooding on the access road."*

The notice's channel supplies no context, but the episode window holds the camping conversation. Understanding records the notice's meaning as a closure report. It relates the notice to the planned trip and marks that link as **inferred**, since it rests only on the name. It leaves three things unresolved: whether it is the same Riverside, whether "until further notice" overlaps the trip dates, and that this is a third-party report, not something the user said. It does not cancel the trip, suggest another campsite, or ask the user anything.

The same four words, "Riverside is closed", typed into a new conversation with nothing recent to connect them to, are understood as a statement about something unknown, with its referent unresolved.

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
- Later processing consuming the understanding (the dashed box): **Direction, not ratified**. This is responsibility 5 on #2544. ADR-0276 §8 wires no consumer, so goal association and the planner still read the raw input.
- Inspection with `assistant episode` and `--json`: **Built**, ADR-0276 §7.
- The example is drawn from the M37 exit run recorded on #2544 (comment of 2026-09-23). Wording is abridged, and the conversation there is the camping conversation.

</details>
