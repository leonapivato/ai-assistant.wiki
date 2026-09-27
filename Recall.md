[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → **Recall**

## What does the assistant recall for an activation?

**Recall** brings the assistant's long-term memories to hand for an activation. It runs first, before the activation is [understood](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation), so understanding can use what it finds. It gathers memories that might bear on the activation, and adds them to the activation's episode, without using or interpreting any of it. It is like the way a remark brings related memories to mind for a human, before any thought about what they mean. The [channel window](https://github.com/leonapivato/ai-assistant/wiki/Channel-window) and [episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window) provide short-term memory, and recall provides long-term memory.

*Working record: this page holds what has been agreed about recall so far (2026-09-26, revised twice on 2026-09-27). Not polished, not ratified.*

```mermaid
flowchart LR
    W["The activation's words"] --> R["Recall<br/>bounded searches<br/>not yet implemented"]
    CW["The channel's recent window"] --> R
    M["Long-term memory"] --> R
    R --> E["The activation's episode<br/>what was recalled"]
    E --> U["Understanding"]
    click U "https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation"
    classDef unbuilt stroke-dasharray: 5 5
    class R unbuilt
```

## What it searches with

Recall runs first, so it has no understanding to build a cue from. It searches with what the activation brings:

| Cue | What it finds |
| --- | --- |
| **The activation's own words** | Memories tied to an exact phrasing, such as a running joke that a particular question always sets off, and memories close to what the words are about. |
| **The recent window of the channel it came on** | Memories about what is already being discussed, when the activation itself is short, such as "make it Sunday". The channel can be any channel, not only a conversation. |

Cues built from the understanding's meaning and references belong to the [recall hook](#the-recall-hook), which runs after understanding.

It searches everything the assistant keeps long-term, including stored beliefs and preferences, the user's own goals, such as a trip they are planning, and older episodes that have dropped out of the episode window. Once understanding's meaning names the task, it also searches **procedural memory**, how the assistant has done this kind of task before.

## Earlier work

Recall does not track open work. Episodes that belong together are linked into **stories** (see [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller#stories)). Recall finds earlier episodes by search; understanding links the activation into their stories. Links that are mechanical, such as a timer firing or an answer to a question in the channel window, are made by rule and need no search. If nothing finds the story, the activation is not linked.

## What it adds

| Part | What it holds |
| --- | --- |
| **The cues** | Each search cue, and for the hook's searches, what set it off (an understanding version, a result, evidence). |
| **What was found** | Each memory's kind (a preference, a belief, a user's goal, an earlier episode, a procedure), its stored identifier, a short excerpt, where it came from (the user or outside content) and how it was found, so the record stays readable if the memory is later deleted. |
| **Excerpts of outside content** | For an earlier episode whose input was outside content, such as an email, the excerpt comes from that episode's understanding or digested evidence, never its raw input. |
| **Nothing found** | An empty result is recorded too, so later phases can tell that recall ran and found nothing from recall never having run. |

## What recall does not do

**Recall provides memories and never uses or interprets them.** It makes two choices, both mechanical. It returns what is closest to its cues, up to a fixed limit, and the audience rules hold back what this activation's audience should not see. Deciding that a memory answers an open question, changes what an activation is for, or is out of date belongs to the phases after it.

**It does not resolve what understanding left unresolved.** A memory close to a cue is a candidate answer, not an answer, and treating it as settled would let a loose match pass as fact. Understanding reads the unresolved matters next to what recall found and decides. What it still cannot settle stays unresolved, and planning decides whether to investigate, ask or go ahead on a stated assumption.

## Rules

- **It always runs.** Whether memory holds something relevant cannot be known without looking, and an empty search costs little.
- **No model.** Recall is a search. Any judgment about what it found belongs to a later phase.
- **Bounded.** A fixed number of searches and a fixed number of results per activation.
- **Audience first.** The audience rules filter memories before anything is returned.
- **Items found through outside content are marked,** so a later phase knows a web page or email set off the memory.

## The recall hook

After the first recall, a **recall hook** runs in parallel with the other phases. It is set off when the episode gains a new understanding version, read results, effects (failures included) or evidence, and searches again with cues built from them, such as the understanding's meaning and references. Recall's own additions never set it off. Planning and closing wait for any pending hook run before they start.

It either adds quietly or contests a reference, which reruns understanding. A found item contests a reference only when it is new since that understanding version was built, the reference was not settled from the user's own recent words (one settled from an email can be contested), its similarity score is close to or above the chosen referent's, and, once a plan exists, the plan cited that reference. An unplaced reference plus a new, well-scoring candidate also reruns understanding. After an action in the world, a contest on a reference the action cited becomes a note for closing. At the rerun limit, a contest becomes an unresolved matter. Contests are recorded so the observer can learn from repeated ones. The full rules are on [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller#the-recall-hook).

## Forgetting and guards

How a "forget that" covers copies of a memory already recalled into episodes, and how a guard on who may see a memory applies when the reply goes out on another channel, are left to the design of those phases. One idea: redact forgotten items whenever episodes are read.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Understanding an activation](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) | The phase after recall, which reads what it found; its meaning and references cue the recall hook. |
| [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) | Where recall and the hook sit among the phases. |
| [Episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window) | The short-term memory of recent episodes that recall's long-term search complements. |

<details>
<summary>Sources and verification</summary>

Checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-26. The source code is unchanged at [d2c25133](https://github.com/leonapivato/ai-assistant/commit/d2c25133).

- Recall as a phase run first, its cues, the hook, what it adds, and every rule on this page: **Direction, not ratified** (owner, 2026-09-26, revised 2026-09-27). Understanding seeing recalled memories would supersede ADR-0276 §1's exclusion of long-term memory.
- What exists: each conversation turn already makes relevance reads of long-term memory before planning, keyed on the goal's statement rather than on an understanding ([`loop.py`](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/orchestration/loop.py)). The default embedder runs on the hub (`FastEmbedEmbedder`, capped by `BoundedEmbedder`), and the search is a `sqlite-vec` table in the memory store ([`sqlite_store.py`](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/memory/sqlite_store.py)), so one search costs milliseconds and no model call. ADR-0276 §5 places understanding before goal association and retrieval so they can read it, and ADR-0276 §8 wires no consumer yet.
- The hook's understanding cue uses fields understanding already records. A dedicated descriptive field (such as `about`) is left until measured misses show it is needed; it would change `ActivationUnderstanding` (ADR-0276 §2) and need an ADR. A field recommending what to search is ruled out, as ADR-0276's instruction already bars a recommended lookup in an unresolved matter.
- The user's goals as knowledge, and no separate record of open work: **Direction, not ratified** (owner, 2026-09-26/27). The nearest built record is `Goal` ([ADR-0249](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0249-the-goal-carries-its-interpretation-the-attempt-carries-the-phase-and-the-planner-returns-its-understanding.md)), which is opened for every conversation turn, and today's `GoalAssociator` both gathers candidates and decides (ADR-0250). The code keeps its names until the redesign replaces those records.
- A later version grounding a reference in a recalled memory needs a new referent kind, because a referent today is the input, a channel item or an episode (ADR-0276 §2). That change needs an ADR.

</details>
