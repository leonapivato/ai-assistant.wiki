[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → [Understanding an activation](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) → **Place window**

## What is the place window?

The **place window** is the recent context that comes with an activation from the place it arrived in, like the thread still in a human's ears. It gives continuity within one place, such as one conversation. The hub hands it to understanding with the input. The window belongs to the place, not to the channel that carried the input, and the assistant keeps no separate history for a channel. Each of its items links to the activation that took it in or wrote it, which is how an input is tied to the matters that came before it in the same place.

## Where it comes from

| The place | Its window |
| --- | --- |
| One that keeps its own history, such as a conversation | Its recent messages, brought in from the medium with the new input |
| One that keeps none, such as the kitchen | The recent episodes on that channel and place |
| One whose history gives its items no lasting identity | The recent episodes on that channel and place, where its kind declares so |

Each item keeps its author: what the user wrote, what the assistant wrote, and anything a channel reports, each marked as such. Before understanding sees the window, the hub applies the audience rules, shows an exchange that is also in the episode window only once, and writes each item into understanding's format.

A place may have nothing before the input. An empty window is shown as missing, which is not proof that nothing came before, and the gap is never filled by searching older history.

## What each item links to

Every item links to the activation it belongs to: the one that **took it in**, by the record its sensor keeps, or the one that **wrote it**, by acting's record of what it sent. The records name each item by the medium's own identity for it, such as a message's place in its conversation, and the sensor brings each item's link with the window, so nothing more is looked up. An activation still running can be linked too.

These links tie an input to the matters that came before it in the place. The [stories](https://github.com/leonapivato/ai-assistant/wiki/Stories) of the activations the window's items link to are the first candidate stories understanding is shown, and understanding can name an item to say that the input belongs with that item's activation. An item that links to no activation is marked **not linkable**, and naming it links nothing.

## How big it is

Each kind of channel declares how much its window holds; for a conversation, a number of its most recent messages.

## Rules

- **The window informs and never authorizes.** Every item keeps its author, so an earlier message, a claimed speaker or a replied-to message never counts as an instruction; only the new input, sent as an instruction, can carry the user's authority. Reading an item does not store it in memory.
- **Work in progress sits beside it, not in it.** An activation still running on the place is shown next to the window, marked in progress, never as one of its items.
- **Audience comes first.** Items pass through the user's audience rules before anything reads them, so in a place that anyone nearby might hear, private records are held back.
- **One exchange counts once.** When the same exchange is in both this window and the [episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window), it is shown once, here, not counted as two pieces of evidence.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window) | Continuity across channels, next to this window's continuity within one place. |
| [Stories](https://github.com/leonapivato/ai-assistant/wiki/Stories) | How an input linked through an item joins the matter that item's activation belongs to. |
| [Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels) | What a channel is and what it decides. |

<details>
<summary>Sources and verification</summary>

Checked against [5166d5bc](https://github.com/leonapivato/ai-assistant/commit/5166d5bc) on 2026-10-09.

- The name: the owner renamed the channel window the place window on 2026-10-09, because the window belongs to the place ([ADR-0292](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/docs/adr/0292-a-channel-is-the-spokes-facing-one-thing-and-the-assistants-edge-is-its-own.md) §10:2). [ADR-0303](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/docs/adr/0303-a-storys-page-is-free-notes-rewritten-whole-and-the-place-window-links-each-item-to-its-activation.md) §7 uses it; [ADR-0276](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/docs/adr/0276-an-activation-is-understood-before-it-is-associated-and-the-understanding-is-retained-with-its-episode.md) §3 and the code keep the earlier name (`ChannelWindow` in [`orchestration/understanding.py`](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/src/ai_assistant/orchestration/understanding.py), and *channel window* in understanding's instruction). Earlier versions of this page are in the [history of Channel window](https://github.com/leonapivato/ai-assistant/wiki/Channel-window/_history).
- The window brought in by the sensor where the medium keeps a history and read from the episodes on that channel and place where it does not, belonging to the place, each kind declaring its size, items keeping their authors and never authorizing: **Ratified**, ADR-0292 §10:1–§10:3. **Built** for the chat: its reader brings the conversation's recent transcript in with the input, each message keeping its author, at most `CHAT_WINDOW_SIZE` (20) messages ([ADR-0293](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/docs/adr/0293-the-hubs-chat-is-a-hosted-medium-and-a-conversation-keeps-its-own-transcript.md) §6:4–§6:5 and §7:5, [`orchestration/chat.py`](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/src/ai_assistant/orchestration/chat.py)). The older conversation paths, typed and spoken, still take the conversation's recorded tail as their window, and other channels what they supply (ADR-0276 §3:1). Places without a history of their own, and a kind whose medium gives its items no stable identity declaring an episode window: **Ratified, not built**, ADR-0292 §10:1, ADR-0303 §7:10.
- Each item linking to the activation that took it in, named by the medium's own item id and brought with the window, and a running activation linkable: **Built**, ADR-0303 §7:1–§7:4 and §7:7, through the chat reader's bookkeeping (ADR-0293 §6:6) for transcript messages, and for a tail record or a supplied item that is one exchange with an episode of the episode window, through that episode (ADR-0301 §1:1); `place_window_links` in `understanding.py`. An item linking to the activation that **wrote** it: **Ratified, not built**, ADR-0303 §7:1, waiting on acting's effect record, so an assistant's message is shown as not linkable until the phases build it. A supplied item whose sensor keeps no record of what it took in stays not linkable except as one exchange (ADR-0303, *What stays open*).
- The not-linkable mark, and naming such an item linking nothing, dropped without a repair: **Built**, ADR-0303 §7:5–§7:6 and §7:8. The stories of the items' activations as the first candidates, newest item first: **Built**, ADR-0303 §7:9, `story_links.py`.
- A running activation shown beside the window: **Ratified, not built**, ADR-0292 §10:4. While a conversation runs one activation at a time, a message written meanwhile waits in the transcript and is taken in when the activation ends (ADR-0293 §6:2–§6:3, **Built**).
- An empty window shown as missing and never compensated by retrieval: **Built**, ADR-0276 §3:7. Items reaching the model as quoted source data, establishing nothing and reaching no memory: **Built**, ADR-0276 §3:6, with ADR-0274 §5's standing clauses.
- Audience rules on stored records before anything reads them: **Built**, ADR-0276 §4 (§4:9 on a place of unbounded audience).
- One exchange counted once: **Built** where a stored episode and an item share an identity, ADR-0276 §3:5, flagged `also_in_episode_window`. On the chat's transcript, a message and the episode of the activation that took it in are not one record, so the same turn can show twice, as a message here and an episode in the episode window; the code does not apply the rule there ([ADR-0301](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/docs/adr/0301-a-story-label-may-name-an-earlier-episode-the-channel-window-shows.md), *What stays open*).

</details>
