[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → **Stories**

## What is a story?

A **story** is the set of episodes that belong together: one matter as it unfolds across several activations, the way a human remembers something going on in their life as one thread rather than as separate moments. Each episode joins a story with a **link**, which says only that it belongs. A story is memory of what happened, not a list of work to do. It lets a later activation find the earlier ones it continues, and it lets the observer see an experience with its context.

```mermaid
flowchart LR
    E1["Episode"] -->|"belongs to"| S["Story"]
    E2["Episode"] -->|"belongs to"| S
    E3["Episode"] -->|"belongs to"| S
    T["Timer or watch"] -.->|"points at"| S
    S --> V["Clean view<br/>read by the phases"]
    S --> L["Change log<br/>read by the observer"]
    classDef unbuilt stroke-dasharray: 5 5
    class S,T,V,L unbuilt
```

## Links

A link says that an episode belongs to the story, who linked it and when, and nothing more. It carries no meaning such as "changes" or "approves": one input can do several things to a matter at once, such as "make it Sunday, then yes", and a single label on a link cannot represent that. What an input does to the matter is part of what the assistant made of it, and is read from the episode.

One episode can belong to several stories. A preference can bear on several separate matters without merging them into one.

## Who links an episode

**By rule, where the hub already knows the story.** Whatever the assistant produces while working inside a story joins it mechanically: its own notes about the matter, the effects of the story's actions, and a timer or watch firing into the story that set it. Effects are written to the story the moment they happen. Links made by rule are facts and do not move.

**By judgment, for everything that arrives from outside.** [Understanding](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) decides that a remark relates to a matter from days ago, and how, and that a message answers a question it reads in the channel window. A channel feature such as replying to a particular message is a strong hint to understanding, not a link: people reply to the wrong message, and membership never depends on which features a channel has. If nothing finds the story, through short-term memory, [recall](https://github.com/leonapivato/ai-assistant/wiki/Recall) or planning reading older episodes, the episode is not linked, and the assistant treats it as new or asks what it refers to.

**What the story brings.** The memories its earlier episodes cited reach the phases that read the story, so a short reply linked to its question's story reaches what the question was built on. [Recall](https://github.com/leonapivato/ai-assistant/wiki/Recall) does not fetch them; it only searches by similarity.

## Links that move

A link made by judgment can turn out wrong, as a human finds out they misunderstood something. A later understanding, the observer, consolidation or the user can move it. Each story keeps two layers:

| Layer | What it holds | Who reads it |
| --- | --- | --- |
| **Clean view** | The current membership and links | The phases, timers and watches |
| **Change log** | One append-only line per change: what was added, moved or removed, by whom and when | The observer and consolidation, which learn from repeated misunderstandings, and explanations of why the assistant thought what it did |

A move never undoes what already happened. When an action relied on a link that later moved, the story keeps a one-line note beside the action.

## What stories are for

| Reader | What it gets |
| --- | --- |
| **Planning** | The earlier plans, questions and answers of the matter, to take up, change or drop |
| **Timers and watches** | The whole matter when they fire, including anything said since they were set |
| **The observer** | Experiences with their context instead of isolated episodes, and the change log's corrections |
| **The user** | Context for answering "what is the assistant working on?": the assistant answers from its memory, grouping episodes by the matter they belong to, while the pending timers, watches and unanswered questions are what it is actually holding |

## Example

A camping trip planned over a week is one story with six episodes:

| Episode | What happened |
| --- | --- |
| 1 | The user asks to book Riverside for Saturday if the weekend is dry; the assistant asks to confirm the site and price |
| 2 | "Yes" |
| 3 | "Actually make it Sunday" |
| 4 | "Yes" |
| 5 | A campground email says the lake trail is closed |
| 6 | The timer fires, the forecast is dry, and the site is booked |

Each is linked the same way: it belongs to the trip. When the timer fires, it reads the story, so it sees the change to Sunday, and a later "never mind" would have reached it too.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) | How the phases read and add to stories. |
| [Episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window) | The short-term memory of recent episodes, the first place a later activation looks for the story it continues. |

<details>
<summary>Sources and verification</summary>

Checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-27.

- Stories, who links, moving links with a clean view and a change log, and what reads stories: **Direction, not ratified** (owner, 2026-09-27).
- A story has no open or finished state, and none is worked out for it: "what is the assistant working on?" is answered from memory like any other question, with stories as context (owner, 2026-10-02). **Direction, not ratified.**
- Links are membership only, with no type: **Direction, not ratified** (owner, 2026-10-02). It replaces the earlier set of typed links (starts, continues, answers, concerns, changes, cancels, approves, spends). Where what an input does to a matter is recorded, and anything for authority (approvals, what spends them, which moves need the user), are left to the designs of understanding and authorizing. They replace an earlier idea of commitments, a separate record of the assistant's open work, which was dropped the same day.
- The observer processing stories: **Direction, not ratified**, following [#2528](https://github.com/leonapivato/ai-assistant/issues/2528) ("A story may span several episodes"), the design issue of the blocked observation milestone, whose prerequisite is phase information in episodes.
- Episodes never change once recorded: **Built**, [ADR-0275](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0275-an-episode-records-one-activation-after-processing-ends.md) §8. That is why links, not episodes, are what move, and why effects are written to the story as they happen rather than when the episode is recorded.
- Story links and cites change `ActivationUnderstanding` ([ADR-0276](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0276-an-activation-is-understood-before-it-is-associated-and-the-understanding-is-retained-with-its-episode.md) §2) and need an ADR. How a story is stored, and when one counts as open or finished, are left to that design.
- Links by rule only where the hub already knows the story (the assistant's own notes, effects, timers and watches); everything from outside, a reply to a particular message included, linked by understanding, with the channel feature as a hint: **Direction, not ratified** (owner, 2026-09-30; supersedes the 2026-09-29 reading that a channel-tied answer is a rule link).
- The memories a story's earlier episodes cited reach the phases that read the story, not through recall: **Direction, not ratified** (owner, 2026-09-29).

</details>
