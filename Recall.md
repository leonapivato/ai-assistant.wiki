[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → **Recall**

## What does the assistant recall for an activation?

**Recall** brings the assistant's long-term memories to hand for an activation, before the activation is [understood](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation), so that understanding can use them. It gathers what might bear on the activation and adds it to the episode without using or interpreting any of it, the way a remark brings related memories to mind for a human before any thought about what they mean. The [channel window](https://github.com/leonapivato/ai-assistant/wiki/Channel-window) and [episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window) are short-term memory; recall is long-term memory. Recall is deliberately thin: short-term memory and understanding carry most of the work of connecting an activation to what came before, and recall adds what they cannot reach. A **recall hook** keeps searching while the activation is processed.

```mermaid
flowchart LR
    W["The activation's words"] --> R["Recall<br/>one search, and links followed"]
    S["The activation's stories"] -->|"memories their episodes cited"| R
    M["Long-term memory"] --> R
    R --> E["The activation's episode<br/>what was recalled"]
    E --> U["Understanding"]
    E -->|"new understanding, results, evidence"| H["Recall hook"]
    H -->|"adds, or contests a reference"| E
    click U "https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation"
    classDef unbuilt stroke-dasharray: 5 5
    class R,H,S unbuilt
```

## Where it looks

| Source | How | What it finds |
| --- | --- | --- |
| **The activation's own words** | One search | Memories tied to an exact phrasing, and memories close to what the words are about, such as the first mention of a matter from long ago. |
| **The activation's [stories](https://github.com/leonapivato/ai-assistant/wiki/Stories)** | Following links, no search | The memories the story's earlier episodes cited. This is how a short reply reaches long-term memory: an answer joins the story of the question it answers, and the question's episode cites what it was built on. |

The channel's recent window is not a cue. Understanding reads it directly as short-term memory, and a search over it would mostly find the same matter again or, on a busy channel, unrelated ones. What understanding makes of the activation is a better cue, and the recall hook searches with it.

It searches everything the assistant keeps long-term: beliefs, preferences, the user's goals and older episodes that have left the episode window. Once understanding names the task, it also searches **procedural memory**, how the assistant has done this kind of task before.

Recall does not track open work. Before understanding, it follows only the stories the activation joined by rule, such as a question it answers or a timer that fired. A story found by understanding reaches recall through the hook.

**Recall suggests candidate stories; it never chooses one.** The stories that episodes in the short-term windows belong to, and the stories of earlier episodes the search found, come back as candidates, each with its recent episodes. Finding them is following links, not another search. The second kind matters most: a matter named in the words but older than the windows can only reach understanding this way before understanding runs. Understanding decides whether and how the activation links to a candidate.

## What it adds

| Part | What it holds |
| --- | --- |
| **The cues** | Each search cue and each story followed, and for the hook's searches, what set it off. |
| **Candidate stories** | Each story suggested, and which window episode or found episode led to it. |
| **What was found** | Each memory's kind, stored identifier, a short excerpt, where it came from (the user or outside content) and how it was found, so the record stays readable if the memory is later deleted. For an earlier episode whose input was outside content, the excerpt comes from its understanding or digested evidence, never its raw input. |
| **Nothing found** | An empty result, so later phases can tell that recall ran and found nothing. |

## Rules

- **It always runs.** Whether memory holds something relevant cannot be known without looking, and an empty search costs little.
- **No model, no interpretation.** Recall returns what is closest to its cues, up to a fixed limit. Deciding that a memory answers an open question, or is out of date, belongs to the phases after it.
- **It resolves nothing.** A memory close to a cue is a candidate, not an answer; understanding decides.
- **Thin.** One search from the activation's words, plus the links of its stories. The rest is left to short-term memory, understanding and the hook.
- **Bounded.** A fixed number of searches and results per activation.
- **Audience first.** The audience rules filter memories before anything is returned.

## The recall hook

The hook runs in parallel with the other phases. It is set off when the episode gains a new understanding version, read results, effects or evidence, and searches again with cues built from them. Recall's own additions never set it off. Planning and closing wait for any pending run before they start.

**It either adds quietly or contests a reference.** A quiet add joins the episode for the next planning round. A contest sends processing back to understanding. A found item contests a reference only when all of these hold:

1. **It is new since that understanding was built.** An item understanding already saw and passed over cannot contest again, so the rule settles.
2. **The reference was not settled from the user's own recent words.** What the user just said beats an old memory; a reference settled from an event, such as an email, can be contested.
3. **Its similarity is close to or above the chosen referent's.**
4. **Once a plan exists, the plan cited that reference.** A better match for someone mentioned in passing does not restart work that never relied on them.

A reference understanding could not place, together with a new, well-matching candidate, also sends processing back to understanding.

**After an action in the world,** a contest on a reference the action cited reruns nothing. It becomes a note for closing, and nothing is redone on its own. **At the rerun limit,** a contest becomes an unresolved matter for planning.

**Contests are recorded.** When the same two memories keep contesting, such as two people with the same name, the observer or consolidation can learn what tells them apart, or ask the user once.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Understanding an activation](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) | The phase after recall, which reads what it found. |
| [Stories](https://github.com/leonapivato/ai-assistant/wiki/Stories) | How the earlier episodes recall finds are linked across activations. |
| [Episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window) | The short-term memory of recent episodes that recall complements. |

<details>
<summary>Sources and verification</summary>

Checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-27. The source code is unchanged at [d2c25133](https://github.com/leonapivato/ai-assistant/commit/d2c25133).

- Recall as a phase run first, its cues, what it adds, its rules and the recall hook: **Direction, not ratified** (owner, 2026-09-26 and 2026-09-27). Understanding seeing recalled memories would supersede ADR-0276 §1's exclusion of long-term memory.
- What exists: each conversation turn already makes relevance reads of long-term memory before planning, keyed on the goal's statement rather than on an understanding ([`loop.py`](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/orchestration/loop.py)). The default embedder runs on the hub (`FastEmbedEmbedder`, capped by `BoundedEmbedder`), and the search is a `sqlite-vec` table in the memory store ([`sqlite_store.py`](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/memory/sqlite_store.py)), so one search costs milliseconds and no model call.
- The hook's cues use fields understanding already records. A dedicated descriptive field (such as `about`) is left until measured misses show it is needed; it would change `ActivationUnderstanding` ([ADR-0276](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0276-an-activation-is-understood-before-it-is-associated-and-the-understanding-is-retained-with-its-episode.md) §2) and need an ADR.
- Recall as thin, one search from the activation's words with no channel-window cue, and stories as a second source followed by links, with candidate stories from the windows' episodes and from found episodes: **Direction, not ratified** (owner, 2026-09-27). Following a story's citations needs citations recorded as memory identifiers, not only as prompt text ([#2528](https://github.com/leonapivato/ai-assistant/issues/2528)'s available and cited).
- The user's goals as knowledge: **Direction, not ratified** (owner, 2026-09-26). The nearest built record is `Goal` ([ADR-0249](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0249-the-goal-carries-its-interpretation-the-attempt-carries-the-phase-and-the-planner-returns-its-understanding.md)), opened for every conversation turn, and today's `GoalAssociator` both gathers candidates and decides (ADR-0250).
- A reference grounded in a recalled memory needs a new referent kind, because a referent today is the input, a channel item or an episode (ADR-0276 §2). That change needs an ADR.
- How a forget covers copies already recalled into episodes, and audience rules when a reply goes out on another channel: left to the design of those phases (owner, 2026-09-27).

</details>
