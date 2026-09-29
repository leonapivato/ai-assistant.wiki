[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → **Recall**

## What does the assistant recall for an activation?

**Recall** brings the assistant's long-term memories to hand for an activation before the activation is [understood](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation), so that understanding can use them. It gathers what might bear on the activation and adds it to the episode without using or interpreting any of it, the way a remark brings related memories to mind for a human before any thought about what they mean. The [channel window](https://github.com/leonapivato/ai-assistant/wiki/Channel-window) and [episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window) are short-term memory; recall is long-term memory, and deliberately thin: short-term memory and understanding carry most of the work of connecting an activation to what came before.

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
    click S "https://github.com/leonapivato/ai-assistant/wiki/Stories"
    classDef unbuilt stroke-dasharray: 5 5
    class H,S unbuilt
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
| **The outcome** | Found, nothing found, failed or timed out, so later phases can tell a recall that found nothing from one that could not look. |
| **The cues** | Each search cue and each story followed, and for the hook's searches, what set it off. |
| **Candidate stories** | Each story suggested, and which window episode or found episode led to it. |
| **What was found** | Each memory's kind, stored identifier, a short excerpt, where it came from (the user or outside content) and how it was found, so the record stays readable if the memory is later deleted. For an earlier episode whose input was outside content, the excerpt comes from its understanding or digested evidence, never its raw input. |

## How it fails

Recall may fail without stopping the activation. It searches within a short time budget of its own, inside the activation's deadline. When memory cannot be searched or the budget runs out, recall records that it failed or ran out of time, understanding is told that recall failed, and processing goes on without recalled memories.

## Rules

- **It always runs.** Whether memory holds something relevant cannot be known without looking, and an empty search costs little.
- **No model, no interpretation.** Recall returns what is closest to its cues. Deciding that a memory answers an open question, or is out of date, belongs to the phases after it.
- **It resolves nothing.** A memory close to a cue is a candidate, not an answer; understanding decides.
- **Thin.** One search from the activation's words, plus the links of its stories, keeping only memories close enough to them, so a short reply with nothing in it, such as "yes", normally recalls nothing. The rest is left to short-term memory, understanding and the hook.
- **Bounded.** A fixed number of searches and results per activation.
- **The user's word first.** What the user said is kept before what a connected source reported, and that before what the assistant worked out.
- **Audience first.** Memories pass the audience rules before anything is returned, by what the activation's channel declares, as for the [episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window).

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

Checked against [d974519b](https://github.com/leonapivato/ai-assistant/commit/d974519b) on 2026-09-29.

- **Built**, [ADR-0281](https://github.com/leonapivato/ai-assistant/blob/d974519b/docs/adr/0281-recall-runs-before-understanding-and-understanding-reads-what-it-found.md) (M39): recall as a stage the controller runs before understanding on every activation it runs (§1, §2); one cue, the activation's input text, with no window or goal cue (§3); reads per band, what the user asserted, then what a source attested, then what the assistant derived (§3); a closeness threshold set per embedder at the composition root and at most `RECALL_ITEM_LIMIT` (3) items kept (§3); no model and no interpretation (§1, §3); the record of the outcome, the cue and each item's kind, stored identifier, excerpt, provenance (`user` or `outside`) and how it was found, written once at capture, with an outside episode's raw input never entering it (§6); failure-tolerant under its own budget, the smaller of `RECALL_BUDGET` (2 seconds) and the time left, with understanding told that recall failed (§5, §7). The threshold's value for the default embedder is still to be measured ([#2601](https://github.com/leonapivato/ai-assistant/issues/2601)).
- Audience: **Built**, ADR-0281 §4 applies the episode windows' audience predicate and, on a pass whose audience is unbounded, recalls no episode at all. Holding back only private episodes, by what the channel declares, as for the episode window: **Direction, not ratified** (owner, 2026-09-28), to be worked out later.
- **Direction, not ratified** (owner, 2026-09-26 and 2026-09-27): stories as a second source followed by links, candidate stories, searching procedural memory once understanding names the task, recall not tracking open work, and the recall hook with its rules. Following a story's citations needs citations recorded as memory identifiers, not only as prompt text ([#2528](https://github.com/leonapivato/ai-assistant/issues/2528)'s available and cited); the hook needs a stage that runs alongside the others ([#2591](https://github.com/leonapivato/ai-assistant/issues/2591)).
- The hook's cues use fields understanding already records. A dedicated descriptive field (such as `about`) is left until measured misses show it is needed; it would change `ActivationUnderstanding` ([ADR-0276](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0276-an-activation-is-understood-before-it-is-associated-and-the-understanding-is-retained-with-its-episode.md) §2) and need an ADR.
- The user's goals as knowledge: **Direction, not ratified** (owner, 2026-09-26). The nearest built record is `Goal` ([ADR-0249](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0249-the-goal-carries-its-interpretation-the-attempt-carries-the-phase-and-the-planner-returns-its-understanding.md)), opened for every conversation turn, and today's `GoalAssociator` both gathers candidates and decides (ADR-0250).
- How a forget covers copies already recalled into episodes, and audience rules when a reply goes out on another channel: left to the design of those phases (owner, 2026-09-27).

</details>
