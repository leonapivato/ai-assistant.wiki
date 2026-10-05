[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → [Understanding an activation](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) → **Episode window**

## What is the episode window?

The **episode window** is what the assistant has been doing lately, across every channel, much as a human recalls the last few things that happened to them. It gives continuity across channels, so something arriving on one channel can be connected to what happened on another.

## What it holds

Each episode in the window shows where it arrived, when, what came in, what the assistant replied, how its processing ended, and what the assistant understood at the time. That earlier understanding is marked as provisional, what the assistant *understood then*, never an established fact. An episode whose input was outside content, such as an email arriving on an inbox, is a report received, never something the user said or the assistant did.

Some things about an earlier episode never reach the window. They are the context that was attached to it, its links to other records, its identifiers and its earlier versions of understanding beyond the latest.

## How it is chosen

The window is a small set of the most recent episodes, taken across all channels with no channel or status filter. There is no cut-off by age. Each episode carries its time instead, and weighing how much a day-old episode still matters is part of understanding. Episodes that other parts of the assistant leave out, such as reports of outside content, are included here, because connecting them is what this window is for.

The choice of method is kept easy to change. It can move from a count to a time span, mix channels, or add a budget, without changing what the window is. Some things would change what it is, and so stay fixed. It is always bounded, always spans every channel, never ranks episodes by how well they match the input, never uses a model to choose, and holds episodes and nothing else.

## Rules

- **Audience comes first.** Episodes pass through the audience rules before anything reads them, according to who the activation's [channel](https://github.com/leonapivato/ai-assistant/wiki/Channels) declares may perceive its output. On a channel that others might perceive, private episodes are held back.
- **One exchange counts once.** An episode that is also an item in the [channel window](https://github.com/leonapivato/ai-assistant/wiki/Channel-window) is shown there, not here.
- **Work in progress sits beside it.** Activations still running, on any channel and place, are shown next to the window, marked in progress, with what they took in and what was understood so far, under the same audience rules, so a correction arriving on one channel can relate to work started on another ([Concurrent activations](https://github.com/leonapivato/ai-assistant/wiki/Concurrent-activations)).

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Channel window](https://github.com/leonapivato/ai-assistant/wiki/Channel-window) | Continuity within one channel, next to this window's continuity across channels. |
| [Activations](https://github.com/leonapivato/ai-assistant/wiki/Activations) | What an activation and its episode are. |
| [Episodes](https://github.com/leonapivato/ai-assistant/wiki/Episodes) | What an episode holds, of which the window shows a part. |
| [Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels) | What a channel declares, including who may perceive its output. |

<details>
<summary>Sources and verification</summary>

Checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-26.

- Activations in progress shown beside the window, across channels and places, under the audience rules: **Direction, not ratified** (owner, 2026-10-05, the phases' pass 0); ADR-0292 §10:4 (**Ratified, not built**) shows a running activation beside the window of its own place.

- What each episode shows, and what it leaves out: **Built**, [ADR-0276](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0276-an-activation-is-understood-before-it-is-associated-and-the-understanding-is-retained-with-its-episode.md) §4 (the projection), [`_EpisodeProjection`](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/orchestration/understanding.py). Only the latest understanding's meaning, ground and unresolved matters are shown.
- How it is chosen: **Built**, ADR-0276 §4. The initial selector ([`RecentEpisodes`](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/orchestration/understanding.py#L200)) takes the `UNDERSTANDING_EPISODE_LIMIT` = 10 most recent episodes by occurrence. There is no age horizon, and no eligibility filter (ADR-0275 §7's flag is superseded for this read). The walls that fix what it is (bounded, all channels, no relevance ranking, no model, episodes only) are ADR-0276 §4. A different selector inside them needs no new ADR.
- Audience filtering: **Built**, ADR-0276 §4. In the code the one case that withholds anything is a spoken activation, which gets no window at all (ADR-0276 §4 reading ADR-0250 §15). Reading the audience from what the channel declares, with spoken input a channel of its own medium, and holding back only private episodes rather than the whole window on a channel others might perceive: **Direction, not ratified** (owner, 2026-09-28; [Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels), #2578). Until then the spoken path is kept, fenced off at the channel's edge ([ADR-0280](https://github.com/leonapivato/ai-assistant/pull/2577) §2, proposed). What makes an episode private is already recorded: every stored record carries who may receive it ([ADR-0217](https://github.com/leonapivato/ai-assistant/blob/d974519b/docs/adr/0217-a-record-carries-who-may-receive-it-and-a-model-may-only-narrow-it.md) §2), so a private episode is one whose receivers do not include everyone who may perceive the channel; the filter reading it that way is not built.
- Same exchange once: **Built**, ADR-0276 §3.
- Ideas under the owner's review on [#2561](https://github.com/leonapivato/ai-assistant/issues/2561) (not in this page's prose): selection by time with salience, and keeping questions the assistant is still waiting on in the window.

</details>
