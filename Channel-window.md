[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → [Understanding an activation](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) → **Channel window**

## What is the channel window?

The **channel window** is the recent context that comes with an activation from the place it arrived in, like the thread still in a human's ears. It gives continuity within one place, such as one conversation. The hub hands it to understanding with the input. It belongs to the place, not the channel, and the assistant keeps no separate history for a channel.

## Where it comes from

| The place | Its window |
| --- | --- |
| One that keeps its own history, such as a conversation | Its recent messages, brought in from the medium with the new input |
| One that keeps none, such as the kitchen | The recent episodes on that channel and place |

Each entry keeps its author: what the user wrote, what the assistant wrote, and anything a channel reports, each marked as such. Before understanding sees the window, the hub applies the audience rules, shows an exchange that is also in the episode window only once, and writes each entry into understanding's format.

A place may have nothing before the input. An empty window is shown as missing, which is not proof that nothing came before, and the gap is never filled by searching older history.

## How big it is

Each kind of channel declares how much its window holds; for a conversation, a number of its most recent messages.

## Rules

- **The window informs and never authorizes.** Every entry keeps its author, so an earlier message, a claimed speaker or a replied-to message never counts as an instruction; only the new input, sent as an instruction, can carry the user's authority. Reading an entry does not store it in memory.
- **Work in progress sits beside it, not in it.** An activation still running on the place is shown next to the window, marked in progress, never as one of its entries.
- **Audience comes first.** Entries pass through the user's audience rules before anything reads them, so in a place that anyone nearby might hear, private records are held back.
- **One exchange counts once.** When the same exchange is in both this window and the [episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window), it is shown once, here, not counted as two pieces of evidence.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window) | Continuity across channels, next to this window's continuity within one. |
| [Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels) | What a channel is and what it decides. |

<details>
<summary>Sources and verification</summary>

Checked against [8fe54b36](https://github.com/leonapivato/ai-assistant/commit/8fe54b36) on 2026-10-05.

- The window coming from the medium where it keeps a history and from the episodes on that channel and place where it does not, belonging to the place, each kind declaring its size, entries keeping their authors and never authorizing, and a running activation shown beside it: **Ratified**, [ADR-0292](https://github.com/leonapivato/ai-assistant/blob/8fe54b36/docs/adr/0292-a-channel-is-the-spokes-facing-one-thing-and-the-assistants-edge-is-its-own.md) §10:1–§10:4. **Built** for the conversation: the chat's reader brings the recent transcript in with the input, each message keeping its author ([ADR-0293](https://github.com/leonapivato/ai-assistant/blob/8fe54b36/docs/adr/0293-the-hubs-chat-is-a-hosted-medium-and-a-conversation-keeps-its-own-transcript.md) §6, `ChatReader._window` in [`orchestration/chat.py`](https://github.com/leonapivato/ai-assistant/blob/8fe54b36/src/ai_assistant/orchestration/chat.py)), replacing the window read from episodes for the chat. Places without a history of their own: **Ratified, not built**.

Earlier, as checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-26, for the window read from episodes:

- What it holds, and the channel supplying it to the hub: **Built** for supplied items. For a conversation, the owner's ruling on #2544 (2026-09-21) is that the channel supplies its recent turns from the hub's records with each item's id equal to the turn's episode id. ADR-0276 §3 builds that by having the hub read the same turns directly rather than copying them into the input's context, which would store them inside every episode. The window and its ids are the same either way.
- Supplied items and the conversation's recorded turns: [ADR-0276](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0276-an-activation-is-understood-before-it-is-associated-and-the-understanding-is-retained-with-its-episode.md) §3, [`_channel_items`](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/orchestration/understanding.py).
- No limit of its own, the channel payload limit refuses rather than truncates, and no per-channel table: ADR-0276 §3, [ADR-0274](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0274-channel-input-and-reply-contract.md) §8.
- Supplied items establish nothing and reach no memory: ADR-0274 §5 (its standing clauses, as ADR-0276 §3 and §4 read them).
- Audience filtering of stored records only: ADR-0276 §4, applying the ADR-0217 §2 predicate at one more site.
- Same exchange once (a channel item id equal to an episode id): ADR-0276 §3.

</details>
