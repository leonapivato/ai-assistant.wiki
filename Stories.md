[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Memory](https://github.com/leonapivato/ai-assistant/wiki/Memory) → **Stories**

## What is a story?

A **story** is the assistant's memory of a **matter**, a situation in the world that goes on across several experiences. It holds which [episodes](https://github.com/leonapivato/ai-assistant/wiki/Episodes) belong to the matter, each joined by a **link** that says only that it belongs, and a smaller matter can belong to a larger one the same way. Beside its members, a story keeps what the assistant needs at hand about the matter while it lasts: **notes**, written by planning or by the user and never changed once written, and a short **summary**, which a **tidy-up** rewrites whole from what has come since. So the assistant reads each new moment in the light of the matter it belongs to, the way a human remembers a stretch of life as one situation rather than as separate moments.

```mermaid
flowchart LR
    subgraph ST["A story"]
        direction TB
        M["Members<br/>episodes and smaller stories"]
        N["Notes"]
        SU["Summary"]
        L["Change log<br/>every change and decision"]
    end
    U["Understanding"] -->|"links each input"| M
    P["Planning"] -.->|"starts, notes,<br/>reorganises"| ST
    O["The user"] -->|"notes and changes,<br/>on request"| ST
    N --> T["Tidy-up"]
    M -->|"new episodes"| T
    EN["Episode notes"] -.-> T
    P -.->|"chooses"| T
    T -->|"rewrites"| SU
    T -->|"flags"| MP["Matters pass"]
    MP -->|"merge, split, move,<br/>group or leave"| M
    click U "https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation"
    click P "https://github.com/leonapivato/ai-assistant/wiki/Planning"
    click M "https://github.com/leonapivato/ai-assistant/wiki/Episodes"
    classDef unbuilt stroke-dasharray: 5 5
    class P,EN unbuilt
```

## Where stories sit in memory

| Memory | What it holds | How things are found in it |
| --- | --- | --- |
| [Place window](https://github.com/leonapivato/ai-assistant/wiki/Place-window) | What a place just saw | Recency, in one place |
| [Episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window) | What the assistant just went through | Recency, across channels |
| [Episodes](https://github.com/leonapivato/ai-assistant/wiki/Episodes) | Each experience of processing an activation | By identity, time or channel |
| Facts and beliefs | What the assistant knows about the world and the user | Similarity, through [recall](https://github.com/leonapivato/ai-assistant/wiki/Recall) |
| **Stories** | Which experiences belong to one matter, and the notes and summary kept about it | **Belonging**: from an episode to its matter, and from the matter to the rest of it |

The windows find what is recent, recall finds what is similar, and stories find what belongs. A booking confirmation that arrives days later is neither similar to the words that asked for it nor recent by the time a timer fires, but it belongs to the same matter.

## Why stories are kept

Which episodes go together, and what matters about them, is not worked out afresh each time it is needed:

- **Some belonging is a fact.** What the assistant does while working on a matter belongs to it, and the hub knows that exactly. Working it out again could only lose it.
- **A judgment is made once and remembered.** When understanding decides that an email is about a dispute with the landlord, every later phase, timer and activation sees the same answer rather than a fresh guess.
- **What was settled stays at hand.** What the user decided weeks ago, in the words it was said, is in the story's notes and summary rather than buried in an old episode.
- **Episodes are frozen; a story can change.** A misread connection is corrected afterwards without touching the episode, and the summary is rewritten as the matter moves on. A log keeps every change to a story's shape.

## What a story keeps

What the assistant knows about a matter has three homes:

| What | Home |
| --- | --- |
| What the matter is, and anything about it that matters while it lasts: what was settled, what the user or others will do, why something was decided, what the assistant is waiting on, what comes next | **The story**: its notes and its summary |
| Where the matter stands: what was done, when things happened, and the larger matters it is part of or the smaller ones it holds | **Worked out from the records** each time a reader needs it, never stored |
| What is true beyond the matter, such as a lasting preference | **Beliefs**, like any lasting knowledge |

The test between the story and beliefs is whether something would still be true and useful if the matter ended. For this matter, what the story keeps outweighs a general belief; a record of what happened outweighs a note, which is only an account of it; and the episodes outweigh the summary written from them.

**Notes** are what anything working on the matter chose to write down: planning while it handles an activation, or the user directly. A note is never changed or removed, and records who wrote it. Writing one is always a choice, so a story may have no notes at all. A note the user writes directly counts exactly as what the user says to the assistant.

**The summary** is a few short lines, the first saying what the matter is. It is rewritten whole, cites nothing, has a size limit, and may be empty. It does not repeat what the records already show: what was booked is a record, while why Sunday was chosen is a line.

**Episode notes** are planning's notes on a single activation. They live with that activation's episode, whether or not it is in a story, and are read wherever the episode is read, the tidy-up included. Open questions, next steps and who is doing what may sit in a story's notes, in an episode's notes or in a timer.

A story has no open or finished state, stored or worked out. "What is the assistant working on?" is answered from memory like any other question, with stories as context.

## The tidy-up

The **tidy-up** keeps a summary current. It reads the summary it replaces, the notes and the finished episodes that have come to the story since, and those episodes' own notes, and writes the new summary in one model call:

- the user's newer statement replaces an older one, whether either was said or written as a note, and a vague later remark leaves the earlier statement standing;
- the user's stated requirements stay until the user changes them;
- a next step that is done, and a question that has been answered, drop off;
- the summary is condensed to fit its size limit.

The hub checks the result by rule and refuses it whole if it fails, leaving the summary as it was.

**Planning chooses when.** For each of its stories, planning sees when the summary was last tidied and how much has come since, and calls the tidy-up when it judges the summary is behind. Nobody waits for a tidy-up, and at most one runs on a story at a time. One that is skipped or late loses nothing, because readers of a summary are also given what came after it. A story that only outside content has reached is not tidied until something else comes to it.

## Links

A link says that a member belongs to the story, who linked it and when, and nothing more. It carries no meaning such as "changes" or "approves": one input can do several things to a matter at once, such as "make it Sunday, then yes", and a single label on a link cannot represent that. What an input does to the matter is read from its episode, and what matters about it may be noted.

A member is one of two things:

- **An activation's episode.** The link names the activation, so an episode can join while it is still being processed.
- **Another story,** when one matter is part of a larger one, as booking a campsite is part of a summer holiday. Linking the story rather than copying its episodes keeps what is known about it, and the larger story follows it as it grows.

Nothing else is a member. Timers and watches point at a story, and effects point at the activation that made them, so a story finds what was done through its current episodes.

One episode can belong to several stories, or to none: one input can be about two matters without making them one.

| When two stories are found to be | They become |
| --- | --- |
| The same matter | One story, by a **merge**. The absorbed story is marked as merged into the other, so what was known about it still resolves, and all its notes go with it. |
| One part of the other | A member of the other. |
| Related but separate, as a trip depends on a car repair | Unchanged. The relation is a note, not a link. |

**No story contains itself.** A link that would close a loop is refused, because a loop is never the right shape: it means one of the judgments is wrong. Whoever was linking decides which: the two are one matter (merge them), only some moments are shared (link those episodes instead), they are two intertwined matters (a larger story holds both), or the link was a mistake.

## How stories start and grow

There is no straight line between a matter and a one-off, for a human or for the assistant, so a story starts by judgment as well as by rule, and a mistake costs little because reorganising is free.

**Understanding links each input.** Before [understanding](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) reads an input, the hub gathers a few **candidate stories**: those of the recent items in the [place window](https://github.com/leonapivato/ai-assistant/wiki/Place-window) first, then those of the [episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window)'s episodes, then those of the episodes [recall](https://github.com/leonapivato/ai-assistant/wiki/Recall) found. Understanding sees each candidate briefly, by the start of its summary, its newest notes and its latest episodes. It names the stories the input belongs with, and any earlier experience it can see that belongs with it: an item of the place window, an episode of the episode window or one recall found, each standing for the activation that took it in or wrote it. A remembered fact is never a link. Where nothing fits, the input is linked to nothing, and the assistant can ask what it refers to. The hub records these links as bookkeeping, the way it records understanding itself; they only add.

**A second mention starts a story.** When an input belongs with an earlier experience that is in no story, the hub starts a story holding both, whether or not planning acts on the input.

**Planning holds most of the control.** It starts a story with its first notes, optionally inside a larger one, writes notes, links, and unlinks, moves, merges, splits and groups stories, each as an action on the assistant's own records. A note never starts a story. The user can write notes and reorganise stories directly, through the story commands.

**By rule, where the hub already knows the story.** An activation the assistant starts from inside a story joins it mechanically, such as a timer or watch firing into the story that set it, or a result it was waiting for. A channel feature such as replying to a particular message is a strong hint to understanding, not a link: people reply to the wrong message.

Understanding may also record that a phrase in the input names a story, as it records what any other phrase refers to. That says what the phrase means and links nothing.

Content from outside, such as a run of thermostat reports, can form a story by the same rules.

## Reorganising stories

A link made by judgment can turn out wrong, as a human finds out they misunderstood something, and two stories can turn out to be one matter, or one story two. The assistant reorganises freely and without telling the user; every change is in the story's change log, shown when asked.

The tidy-up raises a **flag** when a summary looks like two matters, or like another story. For the second, it is shown the stories that share an episode with it and those whose episodes a search finds resembling, each by its summary's first line, only to judge the flag; nothing of theirs is copied. Sharing an episode is not resemblance: one input about two matters belongs to both.

The **matters pass**, a background job that runs with the assistant's other memory upkeep, decides each flag once: merge, split, move, group the stories under a larger one, or leave them. It records every decision in the change log, including leaving the stories as they are and a change it could not apply. A decided flag is raised again only when something new bears on it, the way a careful assistant remembers having checked that two matters are separate.

**Notes move only where they are named.** A split or a move carries exactly the notes whoever makes it names, and a note can move on its own; a merge carries every note, because the two stories are one matter. A moved note keeps its words and its author, and the change log of each story records it.

| Layer | What it holds | Who reads it |
| --- | --- | --- |
| **Membership** | The current members, each with when it was linked and by whom | Everything that reads the story |
| **Change log** | One append-only line per change: what was added, removed, merged, split or moved, each note that moved, and each decision on a flag; by whom (understanding, planning, the matters pass or the user), when, and what triggered it. It holds identities only, never free text | The tidy-up and the matters pass, which are shown past decisions; the user, on request; and explanations of why the assistant thought what it did |

A move never undoes what already happened: what an action did belongs to the activation that did it, and travels with its episode. No story is dissolved: a story left with no members stays.

## Outside content and authority

Nothing raw from outside is written to a story: an email or a web page reaches it only as what understanding or a digest made of it.

A note is **marked** as resting on outside content when the activation that wrote it read outside content, by the hub's record of what it read and never by anyone's judgment. A note the user writes directly is never marked. A summary is marked when its tidy-up read a marked note, an episode carrying outside content, or a marked summary, so the mark stays through every later tidy-up, and the summary's own words say which line came from where. A marked note or summary counts as outside content for planning when it reads it, the way a human remembers that "the email said" something.

Nothing on a story authorizes anything. A note saying the user approved something is text.

## Who sees a story

Belonging to a story changes nothing about who may see an episode: a reader of a story sees its episodes under each episode's own rules.

A story's notes and summary are kept for the user alone, whoever wrote them. They are shown wherever the user's private records may be, such as to the user reading directly or in a typed conversation, and never on a spoken path that others nearby may hear. Where a summary cannot be shown, the reader is told that one was withheld; notes that cannot be shown are simply absent, as any private memory is. The tidy-up and the matters pass work on the assistant's own records, so no reader's rule applies to them.

## Forgetting

Forgetting does not reach stories; how it should is part of the design of learning. A forgotten episode stays a member of its stories, shown as forgotten, and the notes and summary keep what they took from it.

## What stories are for

| Reader | What it gets |
| --- | --- |
| **Understanding** | A brief view of each candidate story, to judge whether the input belongs to it |
| **Planning** | For each story its activation belongs to: the summary, what came since it was tidied and when that was, where the matter stands, the latest episodes, and a brief view of the larger stories it is part of. It may read any other story too |
| **The tidy-up and the matters pass** | A story's own records, to rewrite its summary and to judge its shape |
| **Timers and watches** | The whole matter when they fire, including anything said since they were set |
| **The user** | Mostly answers through conversation, such as "where are we with the trip?", which planning answers from the story. Directly, through the story commands on the command line: the summary, where the matter stands, the notes and the change log, and adding notes and reorganising |

## Example

A camping trip planned over a week is one story with six episodes:

| Episode | What happened | What the story gains |
| --- | --- | --- |
| 1 | The user asks to book Riverside for Saturday if the weekend is dry; the assistant asks to confirm the site and price | Planning starts the story with a note: book Riverside on Saturday if the forecast is dry |
| 2 | "Yes" | Linked, as the answer to the question in the place window |
| 3 | "Actually make it Sunday" | A note: Sunday, not Saturday |
| 4 | "Yes" | Linked |
| 5 | A campground email says the lake trail is closed | Linked, once recall finds the trip's earlier episodes |
| 6 | The timer fires, the forecast is dry, and the site is booked | The booking is a record of this activation, so where the matter stands shows it done |

After the last tidy-up the summary reads "Camping trip to Riverside, on Sunday rather than Saturday" and "The campground's email said the lake trail is closed." It is marked, because it took in the email; it does not say that the site is booked, because the records already show that. When the timer fired, it read the story, so it saw the change to Sunday, and a later "never mind" would have reached it too.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Understanding an activation](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) | How each input is read before it is linked into its stories. |
| [Place window](https://github.com/leonapivato/ai-assistant/wiki/Place-window) | The recent context of the place an input arrived in, whose items an input can be linked through. |
| [Episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window) | The short-term memory of recent episodes, the next place a later activation looks for the story it continues. |
| [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) | How planning reads stories and chooses what to change in them. |
| [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) | How the phases read and add to stories. |

<details>
<summary>Sources and verification</summary>

Checked against [5166d5bc](https://github.com/leonapivato/ai-assistant/commit/5166d5bc) on 2026-10-09, after the owner ruled the story pages milestone, M42, passed ([#2748](https://github.com/leonapivato/ai-assistant/issues/2748)). The design is [ADR-0289](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/docs/adr/0289-a-story-store-holds-which-experiences-belong-to-the-same-matter.md) and [ADR-0300](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/docs/adr/0300-a-story-keeps-a-page-of-notes-and-where-its-matter-stands-is-worked-out-from-records.md), as [ADR-0301](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/docs/adr/0301-a-story-label-may-name-an-earlier-episode-the-channel-window-shows.md), [ADR-0302](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/docs/adr/0302-the-matters-pass-records-what-it-decides-and-a-page-write-refuses-what-its-story-does-not-hold.md), [ADR-0303](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/docs/adr/0303-a-storys-page-is-free-notes-rewritten-whole-and-the-place-window-links-each-item-to-its-activation.md), [ADR-0304](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/docs/adr/0304-a-storys-page-is-its-summary-shown-where-owner-records-are-a-lookalike-is-not-read-and-a-story-is-a-referent.md) and [ADR-0305](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/docs/adr/0305-a-remembered-fact-named-as-a-story-link-is-dropped-quietly-and-withheld-notes-are-absent.md) supersede parts of it; each clause cited below is one in force. ADR-0304 §2 renames a story's page its summary, so the earlier ADRs' *page* means the summary. The code is the store [`memory/story_store.py`](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/src/ai_assistant/memory/story_store.py) and, in `orchestration/`, [`story_links.py`](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/src/ai_assistant/orchestration/story_links.py), [`understanding.py`](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/src/ai_assistant/orchestration/understanding.py), [`story_tidy_up.py`](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/src/ai_assistant/orchestration/story_tidy_up.py), [`matters_pass.py`](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/src/ai_assistant/orchestration/matters_pass.py), [`story_privacy.py`](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/src/ai_assistant/orchestration/story_privacy.py), [`story_standing.py`](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/src/ai_assistant/orchestration/story_standing.py) and [`stories.py`](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/src/ai_assistant/orchestration/stories.py). M42 goes live on the hub with the phases, in one cutover (ADR-0300 §13); until then it runs on test hubs.

**What a story is and keeps**

- A story as the memory of a matter, holding its members, notes and a summary: **Built**, ADR-0289 §2:1–§2:2, and ADR-0300 §3 as ADR-0303 §2 and ADR-0304 §2:1 amend it; the words *matter* and *story* as ADR-0300's Context defines them. Where stories sit among the kinds of memory, and why they are kept: **Direction, not ratified** (owner, 2026-10-03).
- The three homes and the test between the story and beliefs: **Ratified**, ADR-0300 §2. No record stores where a matter stands: **Built**, ADR-0300 §2:1. The precedences planning weighs: **Ratified, not built**, ADR-0300 §2:2, with the reason ADR-0303's header gives.
- Where the matter stands, worked out per reader from the records: **Built**, ADR-0300 §8:1, `story_standing.py` and the CLI's `story standing`. What was done reads acting's effect records, so it stays empty until the phases build them: **Ratified, not built**, ADR-0300 §8:2.
- No open or finished state, and "what is the assistant working on?" answered from memory: **Direction, not ratified** (owner, 2026-10-02). A story's header carries no state: **Built**, ADR-0289 §2:1.
- Notes: who may write one, written by choice, never changed or removed, the activation one was written during kept as history no rule reads, and the user's direct notes counting as what the user says: **Built** for the store and the user's notes, ADR-0303 §2:1–§2:6 and `StoryStore.append_note`; planning's note call: **Ratified, not built**, ADR-0300 §10:2, ADR-0303 §9:3.
- The summary: lines with a first saying what the matter is, citing nothing, capped, possibly empty, not repeating the records: **Built**, ADR-0303 §2:7, §4:5, §5:2–§5:3, ADR-0300 §2:3.
- Episode notes: **Direction, not ratified** (owner, 2026-10-09, on the phases' proposal [#2723](https://github.com/leonapivato/ai-assistant/pull/2723), a draft). The tidy-up and the matters pass reading them with their episode: **Ratified, not built**, ADR-0303 §5:1 and §8:9, binding the phases' decision. Open questions, next steps and who is doing what in a story's notes, an episode's notes or a timer: **Ratified**, ADR-0303 §2:8.

**The tidy-up**

- Its reads, its one completion, its instruction, the hub's checks and the whole refusal, one run at a time, nobody waiting, and no run on a story only outside content has reached: **Built**, ADR-0300 §5:2 and §5:8–§5:11, ADR-0303 §5:1–§5:6 and §5:8, ADR-0304 §3:1 and §7, `story_tidy_up.py`. Readers given what came after the summary: **Built** for understanding's views and the user's (ADR-0300 §6:2, ADR-0303 §10:2).
- Planning choosing the tidy-up, given when each summary was last tidied and how much has come since: **Ratified, not built**, ADR-0300 §10:4 (owner, 2026-10-07). Until the phases replace the turn loop, an engine rule starts a tidy-up once a linked activation's episode is frozen, as test-hub scaffolding removed at the cutover: **Built**, ADR-0300 §5:12, ADR-0303 §5:9, [`story_tidy_up_interim.py`](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/src/ai_assistant/orchestration/story_tidy_up_interim.py).

**Links, starting and reorganising**

- Links as membership only, with no type: **Built**, ADR-0289 §2:2–§2:5, and **Direction, not ratified** (owner, 2026-10-02), replacing the earlier typed links. Members as activations' episodes and other stories, a running activation linkable, a merge keeping the absorbed story's identity, loops refused: **Built**, ADR-0289 §2:2, §3:4–§3:5, §3:8, §3:12, §4:2. The linker deciding what a loop means: **Direction, not ratified** (owner, 2026-10-03). A related but separate matter as a note, not a link: **Ratified**, ADR-0300 §8.
- Effects pointing at the activation that made them, so a story finds them through its episodes: **Ratified, not built**, ADR-0300 §8:2 (owner, 2026-10-08); effect records come with the phases' acting.
- Timers and watches pointing at a story, and an activation started from inside a story joining it by rule: **Direction, not ratified** (owner, 2026-09-30); ADR-0300 §8–§9 leave timers and watches to their own milestone. A channel's reply feature as a hint, not a link: **Direction, not ratified** (owner, 2026-09-30).
- Understanding's candidates, place window first, at most `UNDERSTANDING_STORY_CANDIDATES` (5); their brief views; links through place-window items, episodes and recall's finds; a remembered fact never a link; no link where nothing fits; the links recorded as bookkeeping; the second mention starting a story: **Built**, ADR-0303 §7:1–§7:9, ADR-0300 §6:2, §6:7, §6:9, §6:12, §6:14 and §7, ADR-0305 §3–§4, `story_links.py` and `understanding.py`. An item the assistant wrote linking to the activation that wrote it: **Ratified, not built**, ADR-0303 §7:1, waiting on acting's effect record; until then an assistant's message is shown as not linkable. The assistant asking what an unlinked input refers to: **Direction, not ratified** (owner, 2026-10-05).
- A phrase naming a story, recorded as a reference that links nothing: **Built**, ADR-0304 §8:1–§8:2.
- Planning's story calls (start with first notes and optionally a larger story, note, link, tidy, read, unlink, move, merge, split, group), each an action on the assistant's own records: **Ratified, not built**, ADR-0300 §10:2–§10:6, ADR-0303 §9:1–§9:2, ADR-0304 §9:9, binding the phases' decision. A note never starting a story: **Ratified**, ADR-0300 §9:1 as ADR-0303 amends it. Planning holding most of the control: owner, 2026-10-09. The user's commands: **Built**, ADR-0289 §5:1, ADR-0300 §8:3–§8:4, ADR-0303 §10, ADR-0304 §9:9.
- Stories formed from outside content alone, not tidied until something else comes: **Built**, ADR-0303 §5:8 (owner, 2026-10-09), replacing the 2026-10-03 direction that outside content never starts a story.
- Reorganising freely, shown only on request: **Built**, ADR-0300 §9:6. Flags only from the tidy-up's judgment, the lookalikes shown by their first line and not read, sharing an episode not being resemblance: **Built**, ADR-0303 §5:7, §8:1, §8:3, ADR-0304 §3:2 and §6. The matters pass deciding each flag once, recording every decision, `left` and `not_applied` included, and a decided flag raised again only on something new: **Built**, ADR-0300 §9:3, ADR-0302 §3, §5 and §6, ADR-0303 §8:4–§8:6, `matters_pass.py`, run on consolidation's interval from `app/composition.py`.
- Notes moving only where named, a note moving on its own, a merge carrying every note, each move logged on both stories: **Built**, ADR-0303 §6, ADR-0304 §9. The change log's contents, identities only: **Built**, ADR-0289 §2:4–§2:7, ADR-0302 §3:2, ADR-0304 §9:6–§9:7. A wrong link fixed by the user, the matters pass or planning: **Built** for the user and the pass, ADR-0300 §9:5 as ADR-0303 amends it; planning's: **Ratified, not built**. No story dissolved: **Built**, ADR-0289 §3:3, ADR-0300 §9:4.

**Outside content, privacy and forgetting**

- No raw outside content written to a story; a note marked from the hub's record; the user's notes never marked; the summary's mark from what its run read, sticky across versions: **Built**, ADR-0300 §4:1, ADR-0303 §3:1–§3:4, ADR-0304 §3. A marked note or summary counting as outside content for planning: **Ratified, not built**, ADR-0303 §3:6. Nothing on a story authorizing: **Ratified**, ADR-0300 §4:7.
- Notes and the summary shown only where a record placed for the owner alone may be (a reader of bounded audience), a withheld summary reported and withheld notes absent, and no reader's rule for the tidy-up and the matters pass: **Built**, ADR-0303 §3:9, ADR-0304 §4, ADR-0305 §4, `story_privacy.py`. Episodes shown under their own rules: **Built** for understanding's views and where the matter stands (ADR-0300 §6:3, `story_standing.py`); planning's views follow the same rule when the phases build them. This replaces the 2026-10-03 direction that every member is shown under its own rules alone.
- Forgetting reaching no story, a forgotten episode staying as a forgotten member: **Built**, ADR-0304 §5, ADR-0289 §4:5. It replaces the 2026-10-03 direction (forgetting an episode removing it from its stories, a story with no members gone, a summary as a belief withdrawn by forgetting, and what forgetting a story forgets), which returns to the design of learning.
- Readers: understanding, the tidy-up, the matters pass and the user's story commands (`story summary`, `story standing`, `story note` and `story move` beside ADR-0289's group): **Built**, ADR-0300 §6, §8:3–§8:4, ADR-0303 §10, ADR-0304 §2:3. Planning's view: **Ratified, not built**, ADR-0300 §8 and §10:7. Timers and watches reading the story: **Direction, not ratified** (owner, 2026-09-27). The commands are on the command line alone (ADR-0303 §10:5); which other surface carries them is open (ADR-0300, *What stays open*).

**Retired, and open**

- The observer, which the earlier page had reading stories and forming their summaries, was retired by ADR-0285. How lasting knowledge reaches beliefs from stories, the user's direct notes included, waits for observation and consolidation to be designed (ADR-0300, *What stays open*), and so does connecting remembered facts to stories ([#2811](https://github.com/leonapivato/ai-assistant/issues/2811)).
- The memories a story's earlier episodes cited reaching the phases through the story (owner, 2026-09-29) was deferred in the phases walk of 2026-10-05 ([#2528](https://github.com/leonapivato/ai-assistant/issues/2528)), so it is not on the page.
- When a summary's mark can be cleared, and what a sticky mark costs later actions, belong to the authority milestone ([#2798](https://github.com/leonapivato/ai-assistant/issues/2798)).
- A note left on the wrong story raises no flag, so the matters pass's note-only move is not reached in the case it exists for ([#2809](https://github.com/leonapivato/ai-assistant/issues/2809)).
- Also open in the ADRs: how a later understanding corrects a wrong link; what an unlink does to notes; privacy beyond the owner-only minimum; what planning is shown of notes where they may not be shown; a story label naming an episode that records no activation ([#2812](https://github.com/leonapivato/ai-assistant/issues/2812)); facts that become past; small stories crowding the candidates; very long matters; and the numbers (the summary's cap, a note's bound, the candidates' count).

</details>
