[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → **Recall**

## What does the assistant recall for an activation?

**Recall** brings the assistant's long-term memories to hand for an activation. It gathers what might bear on the activation and adds it to the episode, for any later phase to use, without using or interpreting any of it, the way a remark brings related memories to mind for a human before any thought about what they mean.

![Recall reads the episode and searches long-term memory by similarity with what it holds: the activation's words, and more once the episode holds an understanding. It keeps only close matches, a few at most, the user's word first, writes what it found back to the episode, and hands its outcome, found, nothing found, failed or timed out, back to the controller.](images/recall-episode.svg)

## How it searches

Recall looks **by similarity**: it finds the memories closest in meaning to its cues, among the facts the assistant knows and older episodes. It keeps only memories close enough to a cue, and a few at most, so a short reply with nothing in it, such as "yes", normally recalls nothing.

Recall runs twice, one after the other. The first run, before understanding, searches with the activation's words. The second, once understanding has recorded what the activation means and what it refers to, searches with that, so "the kids" can bring back their names and ages. What either run finds joins the episode for the phases after it. An episode either run finds is shown by its records, such as what it was understood to mean, never by the raw outside input it began with. Recall knows nothing of when the other phases run: when it runs belongs to the [controller](https://github.com/leonapivato/ai-assistant/wiki/Controller).

For each earlier episode it finds, recall also says which [stories](https://github.com/leonapivato/ai-assistant/wiki/Stories) that episode belongs to, by looking it up, never by searching, so understanding can link the input to a matter no longer in view.

Memory needed later, such as the user's diet when planning compares restaurants, is not recall's to find. [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) searches memory itself when it needs to, as a read of the assistant's own records.

**The user's word first.** Recall looks through what the user said, then what a connected source reported, then what the assistant worked out, and keeps them in that order.

The channel's recent window is not a cue. It is already short-term memory, and a search over it would mostly find the same matter again or, on a busy channel, unrelated ones.

## What it adds

| Part | What it holds |
| --- | --- |
| **The outcome** | Found, nothing found, failed or timed out, so later phases can tell a recall that found nothing from one that could not look. |
| **The cues** | Each cue recall searched with. |
| **What was found** | Each memory's kind, stored identifier, a short excerpt, whether the user said it, a source reported it or the assistant worked it out, whether it rests on outside content, and how it was found, so the record stays readable if the memory is later deleted. For an earlier episode whose input was outside content, the excerpt comes from its understanding, never its raw input. |

## How it fails

Recall may fail in two ways without stopping the activation. It searches within a short time budget of its own, inside the activation's deadline. When memory cannot be searched or that budget runs out, recall records that it failed or ran out of time, so the episode says recall failed rather than found nothing, and processing goes on without recalled memories. Any other failure, or the activation's own deadline having passed, ends processing by the [controller's](https://github.com/leonapivato/ai-assistant/wiki/Controller) fixed default.

## Rules

- **It always runs.** Whether memory holds something relevant cannot be known without looking, and an empty search costs little.
- **No model, no interpretation.** Recall returns what is closest to its cues. Deciding that a memory answers an open question, or is out of date, belongs to the phases after it.
- **It resolves nothing.** A memory close to a cue is a candidate, not an answer; the phases after it decide.
- **Thin.** A few close matches at most for each cue. The rest is left to short-term memory and the phases after it.
- **Outside content still passes through a reader.** What recall finds reaches planning only as a reader left it. An earlier episode whose input was outside content is given as its understanding; a fact stored word for word from outside content goes through [digesting](https://github.com/leonapivato/ai-assistant/wiki/Digesting) before planning sees it, like a read's unstructured result ([Model calls](https://github.com/leonapivato/ai-assistant/wiki/Model-calls)).
- **Audience first.** Memories pass the audience rules before anything is returned, by what the activation's channel declares, as for the [episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window).

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Understanding an activation](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) | How an activation is understood, including how recalled memories are read. |
| [Stories](https://github.com/leonapivato/ai-assistant/wiki/Stories) | How the earlier episodes recall finds are linked across activations. |
| [Episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window) | The short-term memory of recent episodes that recall complements. |

<details>
<summary>Sources and verification</summary>

Checked against [d974519b](https://github.com/leonapivato/ai-assistant/commit/d974519b) on 2026-09-29.

- **Built**, [ADR-0281](https://github.com/leonapivato/ai-assistant/blob/d974519b/docs/adr/0281-recall-runs-before-understanding-and-understanding-reads-what-it-found.md) (M39): recall as a stage the controller runs before understanding on every activation it runs (§1, §2); one cue, the activation's input text, with no window or goal cue (§3); reads per band, what the user asserted, then what a source attested, then what the assistant derived (§3); a closeness threshold set per embedder at the composition root and at most `RECALL_ITEM_LIMIT` (3) items kept (§3); no model and no interpretation (§1, §3); the record of the outcome, the cue and each item's kind, stored identifier, excerpt, provenance (`user` or `outside`) and how it was found, written once at capture, with an outside episode's raw input never entering it (§6); failure-tolerant under its own budget, the smaller of `RECALL_BUDGET` (2 seconds) and the time left, with understanding told that recall failed (§5, §7). The threshold's value for the default embedder is still to be measured ([#2601](https://github.com/leonapivato/ai-assistant/issues/2601)).
- Audience: **Built**, ADR-0281 §4 applies the episode windows' audience predicate and, on a pass whose audience is unbounded, recalls no episode at all. Holding back only private episodes, by what the channel declares, as for the episode window: **Direction, not ratified** (owner, 2026-09-28), to be worked out later.
- Recall running twice in sequence, the second time with what understanding found, and planning searching memory itself as a read of the assistant's own records ([ADR-0292](https://github.com/leonapivato/ai-assistant/blob/8fe54b36/docs/adr/0292-a-channel-is-the-spokes-facing-one-thing-and-the-assistants-edge-is-its-own.md) §12:3, **Ratified, not built**): **Direction, not ratified** (owner, 2026-10-05, the phases' pass 0). Which parts of an understanding it searches with is left open. Set aside the same day, until use shows wrong references slipping through: recall running again whenever the episode gains something new, contests, and the hook running alongside the phases ([#2591](https://github.com/leonapivato/ai-assistant/issues/2591)).
- Recall bringing the stories of the episodes it finds, by the story store's lookup: **Direction, not ratified** (owner, 2026-10-07).
- **Direction, not ratified** (owner, 2026-10-11, the passes over the ADRs [#2723](https://github.com/leonapivato/ai-assistant/pull/2723) converts into): the second run runs before planning's first round, and only planning sees what it finds; an episode is shown by its records, with the labels of the stories it is in, never its raw outside input (as ADR-0281 §6 already does for recall's record).
- Outside content reaching planning only through a reader: **Direction, not ratified** (owner, 2026-10-05). Checked against [8fe54b36](https://github.com/leonapivato/ai-assistant/commit/8fe54b36): `_excerpt_of` in [`orchestration/recall.py`](https://github.com/leonapivato/ai-assistant/blob/8fe54b36/src/ai_assistant/orchestration/recall.py) gives an outside episode's understanding, never its input (ADR-0284 §2:3, **Built**), but returns a semantic record's `fact` as stored, attested ones included. Today only understanding reads recall's items, and it may read outside content; once planning reads them, those records owe the digest.
- A story's cited memories reach the phases through the story, not through recall; where they are resolved is left to the design of stories: **Direction, not ratified** (owner, 2026-09-29). Set aside when the page was aligned with the build (owner, 2026-09-29): recall suggesting candidate stories, and searching procedural memory. Following citations needs them recorded as memory identifiers ([#2528](https://github.com/leonapivato/ai-assistant/issues/2528)).
- The second run's cues use fields understanding already records. A dedicated descriptive field (such as `about`) is left until measured misses show it is needed; it would change `ActivationUnderstanding` ([ADR-0276](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0276-an-activation-is-understood-before-it-is-associated-and-the-understanding-is-retained-with-its-episode.md) §2) and need an ADR.
- How a forget covers copies already recalled into episodes, and audience rules when a reply goes out on another channel: left to the design of those phases (owner, 2026-09-27).

</details>
