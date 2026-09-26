[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → **Recall**

## What does the assistant recall for an activation?

**Recall** brings the assistant's long-term memories to hand for an activation, straight after it is [understood](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation). It gathers memories and the assistant's open commitments that might bear on the activation, and adds them to the activation's episode, without using or interpreting any of it. It is like the way a remark brings related memories to mind for a human, before any thought about what they mean. The [channel window](https://github.com/leonapivato/ai-assistant/wiki/Channel-window) and [episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window) provide short-term memory, and recall provides long-term memory.

*Placeholder: this page holds what has been agreed about recall so far.*

```mermaid
flowchart LR
    W["The activation's words"] --> R["Recall<br/>two bounded searches<br/>not yet implemented"]
    U["The understanding<br/>meaning and references"] --> R
    M["Long-term memory"] --> R
    C["The assistant's commitments"] --> R
    R --> E["The activation's episode<br/>what was recalled"]
    click U "https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation"
    classDef unbuilt stroke-dasharray: 5 5
    class R unbuilt
```

## What it searches with

Recall searches twice, once with each cue, because each finds what the other misses.

| Cue | What it finds |
| --- | --- |
| **The activation's own words** | Memories tied to an exact phrasing, such as a running joke that a particular question always sets off. |
| **A cue built from the understanding** | Memories tied to the meaning, such as a preference about how an answer should be given. It is built from the understanding's meaning and its references, and what they point at. |

It searches everything the assistant keeps long-term, including stored beliefs and preferences, the user's own goals, such as a trip they are planning, and older episodes that have dropped out of the episode window.

## Commitments

A **commitment** is work the assistant has taken on for the user that outlives one activation, such as booking a campsite if the weekend is dry, with the user's instructions attached. A user's **goal** is different. It is something the user is aiming at, which the assistant knows about but has not taken on. A commitment often serves one of the user's goals.

Recall brings a bounded list of candidate commitments, found three ways:

| How | Which commitments |
| --- | --- |
| **By rule** | Those open in the activation's conversation, because a reply such as "make it Sunday" shares no words with what it continues. |
| **By rule** | Those most recently engaged. |
| **By search** | Those close to either cue. |

Recall only gathers candidates. A later phase decides how the activation relates to each one: whether it continues one, concerns one without becoming part of it, starts a new one, or relates to none. That phase can only choose among the candidates recall offered, and when two fit equally it does not guess.

## What it adds

| Part | What it holds |
| --- | --- |
| **The cues** | Both search cues, with the understanding version the second was built from, so a later version shows this recall is out of date. |
| **What was found** | Each memory's or commitment's kind (a preference, a belief, a user's goal, an earlier episode, a commitment), its stored identifier, a short excerpt and how it was found, so the record stays readable if the memory is later deleted. |
| **Nothing found** | An empty result is recorded too, so later phases can tell that recall ran and found nothing from recall never having run. |

## What recall does not do

**Recall provides memories and commitments and never uses or interprets them.** It makes two choices, both mechanical. It returns what is closest to its cues or what a rule always includes, up to a fixed limit, and the audience rules hold back what this activation's audience should not see. Deciding that a memory answers an open question, changes what an activation is for, or is out of date belongs to the phases after it.

**It does not resolve what understanding left unresolved.** A memory close to a cue is a candidate answer, not an answer, and treating it as settled would let a loose match pass as fact. A later phase that judges reads the unresolved matters next to what recall found and decides. If that changes what the activation means or refers to, the result is a new version of the understanding. If it concerns what the activation is for, it belongs to that phase's own result.

## Rules

- **It always runs.** Whether memory holds something relevant cannot be known without looking, and an empty search costs little.
- **No model.** Recall is a search. Any judgment about what it found belongs to a later phase.
- **Bounded.** A fixed number of searches and a fixed number of results per activation.
- **Audience first.** The audience rules filter memories before anything is returned.
- **It runs again when the understanding changes,** because its second cue is built from the understanding.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Understanding an activation](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) | The phase before recall, whose meaning and references build its second cue. |
| [Episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window) | The short-term memory of recent episodes that recall's long-term search complements. |

<details>
<summary>Sources and verification</summary>

Checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-26. The source code is unchanged at [d2c25133](https://github.com/leonapivato/ai-assistant/commit/d2c25133).

- Recall as a phase, both cues, what it adds, and every rule on this page: **Direction, not ratified** (owner, 2026-09-26).
- What exists: each conversation turn already makes relevance reads of long-term memory before planning, keyed on the goal's statement rather than on an understanding ([`loop.py`](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/orchestration/loop.py)). The default embedder runs on the hub (`FastEmbedEmbedder`, capped by `BoundedEmbedder`), and the search is a `sqlite-vec` table in the memory store ([`sqlite_store.py`](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/memory/sqlite_store.py)), so one search costs milliseconds and no model call. ADR-0276 §5 places understanding before goal association and retrieval so they can read it, and ADR-0276 §8 wires no consumer yet.
- The understanding cue uses fields understanding already records. A dedicated descriptive field (such as `about`) is left until measured misses show it is needed; it would change `ActivationUnderstanding` (ADR-0276 §2) and need an ADR. A field recommending what to search is ruled out, as ADR-0276's instruction already bars a recommended lookup in an unresolved matter.
- Commitments, the user's goals as knowledge, and candidate commitments chosen by rule and by search: **Direction, not ratified** (owner, 2026-09-26). The nearest built record is `Goal` ([ADR-0249](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0249-the-goal-carries-its-interpretation-the-attempt-carries-the-phase-and-the-planner-returns-its-understanding.md)), which is opened for every conversation turn with the request copied into its first revision, and today's `GoalAssociator` both gathers candidates and decides (ADR-0250). The code keeps its names until the redesign replaces those records.
- A later version grounding a reference in a recalled memory needs a new referent kind, because a referent today is the input, a channel item or an episode (ADR-0276 §2). That change needs an ADR.

</details>
