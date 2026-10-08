[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Memory](https://github.com/leonapivato/ai-assistant/wiki/Memory) → **Stories**

## What is a story?

A **story** is the assistant's memory of which experiences belong to the same matter. Each [episode](https://github.com/leonapivato/ai-assistant/wiki/Episodes) is one experience; a story says that several of them are one thing going on, the way a human remembers a move or an illness as one situation rather than as separate moments, and reads each new moment in the light of the situation it belongs to. Each episode joins a story with a **link**, which says only that it belongs; a smaller matter can belong to a larger one the same way. A story holds no text, no state and no authority: what the matter is about is read from its episodes, and what the assistant has learned about it is kept as knowledge about the story, outside it.

```mermaid
flowchart LR
    E1["Episode"] -->|"belongs to"| S["Story"]
    E2["Episode"] -->|"belongs to"| S
    S2["Smaller story"] -->|"belongs to"| S
    B["Beliefs about the matter"] -.->|"about"| S
    T["Timer or watch"] -.->|"points at"| S
    S --> V["Clean view<br/>read by the phases"]
    S --> L["Change log<br/>read by the observer"]
    classDef unbuilt stroke-dasharray: 5 5
    class S,S2,B,T,V,L unbuilt
```

## Where stories sit in memory

| Memory | What it holds | How things are found in it |
| --- | --- | --- |
| [Channel window](https://github.com/leonapivato/ai-assistant/wiki/Channel-window) | What a channel just carried | Recency, on one channel |
| [Episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window) | What the assistant just went through | Recency, across channels |
| [Episodes](https://github.com/leonapivato/ai-assistant/wiki/Episodes) | Each experience of processing an activation | By identity, time or channel |
| Facts and beliefs | What the assistant knows about the world and the user | Similarity, through [recall](https://github.com/leonapivato/ai-assistant/wiki/Recall) |
| **Stories** | Which experiences belong together | **Belonging**: from an episode to its matter, and from the matter to the rest of it |

The windows find what is recent, recall finds what is similar, and stories find what belongs. A booking confirmation that arrives days later is neither similar to the words that asked for it nor recent by the time a timer fires, but it belongs to the same matter.

## Why stories are kept

Which episodes go together is not worked out afresh each time it is needed:

- **Some belonging is a fact.** What the assistant does while working on a matter belongs to it, and the hub knows that exactly. Working it out again could only lose it.
- **A judgment is made once and remembered.** When understanding decides that an email is about a dispute with the landlord, every later phase, timer and activation sees the same answer rather than a fresh guess.
- **Episodes are frozen; belonging can change.** A misread connection is corrected afterwards without touching the episode. A story is the part of memory about episodes that can change after they are written, which is why it keeps a log of its changes.

A story is not a list of work to do (what is pending lives in timers, watches and questions), not where meaning lives (what an input did to the matter is in its episode), and not a summary.

## When a story starts

A story starts when something connects moments: a second experience that belongs with the first, or something left pending, such as a timer, a watch, an unanswered question or an action whose result will come back. A one-off exchange starts no story.

## Links

A link says that a member belongs to the story, who linked it and when, and nothing more. It carries no meaning such as "changes" or "approves": one input can do several things to a matter at once, such as "make it Sunday, then yes", and a single label on a link cannot represent that. What an input does to the matter is part of what the assistant made of it, and is read from the episode.

A member is one of two things:

- **An activation's episode.** The link names the activation, so an episode can join while it is still being processed.
- **Another story,** when one matter is part of a larger one, as booking a campsite is part of a summer holiday. Linking the story rather than copying its episodes keeps what is known about it, and the larger story follows it as it grows.

Nothing else is a member. Beliefs reach stories through what they are about and the episodes they cite; timers and watches point at stories, and effects point at the activation that made them, so a story finds its effects through its current episodes.

One episode can belong to several stories, or to none. A preference can bear on several separate matters without merging them into one.

| When two stories are found to be | They become |
| --- | --- |
| The same matter | One story, by a **merge**. The absorbed story is marked as merged into the other, so what was known about it still resolves. |
| One part of the other | A member of the other. |
| Related but separate, as a trip depends on a car repair | Unchanged. The relation is knowledge about both, not a link. |

**No story contains itself.** A link that would close a loop is refused, because a loop is never the right shape: it means one of the judgments is wrong. Whoever was linking decides which: the two are one matter (merge them), only some moments are shared (link those episodes instead), they are two intertwined matters (a larger story holds both), or the link was a mistake.

## Who links an episode

**By rule, where the hub already knows the story.** An activation the assistant starts from inside a story joins it mechanically, such as a timer or watch firing into the story that set it, or an action's result coming back. The effects of its actions are their own records, written the moment they happen and pointing at the activation that made them, so a split, a merge or a corrected link moves them with their episode; the story itself holds only membership. Links made by rule are facts and do not move.

**By judgment, for everything that arrives from outside.** [Understanding](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) decides that a remark relates to a matter from days ago, and how, and that a message answers a question it reads in the channel window. A channel feature such as replying to a particular message is a strong hint to understanding, not a link: people reply to the wrong message. Where understanding cannot tell which of several open questions a message answers, it links it to none, and the assistant asks which one was meant. If nothing finds the story, through short-term memory, [recall](https://github.com/leonapivato/ai-assistant/wiki/Recall) or planning reading older episodes, the episode is not linked, and the assistant treats it as new or asks what it refers to.

**What the story brings.** The memories its earlier episodes cited reach the phases that read the story, so a short reply linked to its question's story reaches what the question was built on. [Recall](https://github.com/leonapivato/ai-assistant/wiki/Recall) does not fetch them; it only searches by similarity.

## Links that move

A link made by judgment can turn out wrong, as a human finds out they misunderstood something. A later understanding, the observer, consolidation or the user can move it. Each of them changes membership directly rather than proposing a change for someone else to make: membership grants nothing, and the change log keeps every change reversible. A story found to hold two matters is **split**, some of its members moving to a new story. Each story keeps two layers:

| Layer | What it holds | Who reads it |
| --- | --- | --- |
| **Clean view** | The current membership and links | The phases, timers and watches |
| **Change log** | One append-only line per change: what was added, removed, merged or split, by whom (which rule, understanding, the observer or the user), when, and what triggered it, such as the episode that led to it. It holds identities only, never free text, so nothing forgotten can survive in it | The observer and consolidation, which learn from repeated misunderstandings, and explanations of why the assistant thought what it did |

A move never undoes what already happened. When an action relied on a link that later moved, the change log shows it, and the observer learns from it; nothing is added to the story.

## Forgetting

Forgetting an episode removes it from every story it belongs to. Because the change log holds only identities, nothing of the episode survives there. A story left with no members is gone.

A summary of a story is a belief about it, so it rests on the episodes it was formed from, and forgetting any of them withdraws it: a summary may hold exactly what was forgotten. The story keeps its remaining members, which no summary now covers, so the observer is due to form a new one from what is left. Until then, the story is read from its episodes.

Forgetting a story forgets the matter: everything that is only part of it, and nothing that also belongs to something the user did not ask to forget.

| What | When the story is forgotten |
| --- | --- |
| The story and its change log | Forgotten |
| Beliefs about the story | Forgotten |
| Members that belong to no other story, episodes and smaller stories alike | Forgotten, and with an episode every belief resting on it |
| Members that also belong to another story | Kept; they only leave this story |
| Timers and watches pointing at the story | Cancelled |
| Records of its effects | Forgotten; what was done in the world is not undone |

Which matter a request to forget means is understood like any other input, and asked about when unclear.

A story has no retention period of its own: it lasts as long as it has members, each kept for its own period.

## Who sees a story

Belonging to a story changes nothing about who may see an episode. A reader of a story sees each member under that episode's own rules, so a story shared across settings never carries a private moment into a place it could not reach on its own.

Content from outside can be a member, and stays marked by where it came from, as everywhere else. It joins a story only by rule, such as the reply a watch was waiting for, or by understanding's judgment; it never starts a story by itself.

## What is learned about a story

A story is more than its episodes through what the assistant learns about the matter, such as where it stands or what it has been about so far. That is kept as knowledge, outside the story, the way what is learned from an episode is kept apart from the episode: the story stays the grouping, and its interpretation can be revised as it grows.

A belief keeps two things apart:

| | What it points at |
| --- | --- |
| **What supports it** | Always episodes. They are fixed, so a belief's support never changes when a link moves, and forgetting an episode reaches every belief resting on it. |
| **What it is about** | A story, when the belief is about the matter itself, such as "the trip is booked for Sunday". A belief about something else, such as a preference the matter showed, is about that instead and reaches the story through its episodes. |

Reading a matter combines the story with what is known about it, as a memory read rather than a part of the story. Because a belief about a story cites the episodes it was formed from, a reader can see which members joined after it and read only those beside it. What each reader takes is part of that reader's design.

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
- A story as the memory of which experiences belong to the same matter, where it sits among the kinds of memory, and why it is kept rather than worked out when needed: **Direction, not ratified** (owner, 2026-10-03).
- The store is **Built** at [350deaf6](https://github.com/leonapivato/ai-assistant/commit/350deaf6) under [ADR-0289](https://github.com/leonapivato/ai-assistant/blob/350deaf6/docs/adr/0289-a-story-store-holds-which-experiences-belong-to-the-same-matter.md), and was live-checked on 2026-10-04 (#2587). It covers membership of activations and stories, the clean view and append-only change log, merge, split and the loop refusal, and the `assistant story` commands for testing. No phase produces or reads a story yet. Forgetting stories is delayed to a later forgetting milestone: until then a forgotten episode stays in its stories and shows as forgotten.
- A story starts only when something connects moments; members are activations' episodes and other stories, nothing else; merges keep the absorbed story's identity; relations between separate matters are knowledge, not links; a link that would close a loop is refused and the linker decides what it means: **Direction, not ratified** (owner, 2026-10-03).
- Effects pointing at the activation that made them, found by a story through its episodes: **Direction, not ratified** (owner, 2026-10-08), replacing effects pointing at the story. Effects as their own records; a link an action relied on moving is seen through the change log, with nothing added to the story; linkers change membership directly; merge and split; the change log's contents with no free text; forgetting an episode removes it from its stories and an empty story is gone: **Direction, not ratified** (owner, 2026-10-03).
- A story's summary is a belief about it and is withdrawn when an episode it rests on is forgotten, then formed again from what is left: **Direction, not ratified** (owner, 2026-10-03).
- Forgetting a story: the story, its log and beliefs about it, members belonging nowhere else and what rests on them; shared members only leave; its timers and watches cancelled; effects not undone; which matter is meant is understood like any input: **Direction, not ratified** (owner, 2026-10-03).
- No retention period of a story's own; membership changes nothing about who may see an episode; outside content as a member, joining only by rule or judgment and never starting a story: **Direction, not ratified** (owner, 2026-10-03).
- What is learned about a story is kept as knowledge outside it; a belief's support is always episodes and what it is about may be a story; reading a matter combines the two, and how much each reader takes is that reader's design: **Direction, not ratified** (owner, 2026-10-03).
- Links are membership only, with no type: **Direction, not ratified** (owner, 2026-10-02). It replaces the earlier set of typed links (starts, continues, answers, concerns, changes, cancels, approves, spends). Where what an input does to a matter is recorded, and anything for authority (approvals, what spends them, which moves need the user), are left to the designs of understanding and authorizing. They replace an earlier idea of commitments, a separate record of the assistant's open work, which was dropped the same day.
- The observer processing stories: **Direction, not ratified**, following [#2528](https://github.com/leonapivato/ai-assistant/issues/2528) ("A story may span several episodes"), the design issue of the blocked observation milestone, whose prerequisite is phase information in episodes.
- Episodes never change once recorded: **Built**, [ADR-0275](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0275-an-episode-records-one-activation-after-processing-ends.md) §8. That is why links, not episodes, are what move, and why effects are written as their own records as they happen rather than when the episode is recorded.
- Story links and cites change `ActivationUnderstanding` ([ADR-0276](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0276-an-activation-is-understood-before-it-is-associated-and-the-understanding-is-retained-with-its-episode.md) §2) and need an ADR. How a story is stored, and when one counts as open or finished, are left to that design.
- A message whose question is unclear linking to none, and the assistant asking which was meant: **Direction, not ratified** (owner, 2026-10-05, the phases' pass 0). Questions and answers are ordinary messages, so an answer joins its question's story by understanding's judgment, a reply to the question being a strong hint (owner, 2026-10-05: questions and answers are ordinary messages, which would supersede ADR-0293 §6's options and an answer naming its question; recorded when the phases' ADRs are written). Approvals are stored when the user gives them and found through the story ([Authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing)).
- Links by rule only where the hub already knows the story (the assistant's own notes, effects, timers and watches); everything from outside, a reply to a particular message included, linked by understanding, with the channel feature as a hint: **Direction, not ratified** (owner, 2026-09-30; supersedes the 2026-09-29 reading that a channel-tied answer is a rule link).
- The memories a story's earlier episodes cited reach the phases that read the story, not through recall: **Direction, not ratified** (owner, 2026-09-29).

</details>
