[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Activations](https://github.com/leonapivato/ai-assistant/wiki/Activations) → [Processing an activation](https://github.com/leonapivato/ai-assistant/wiki/Processing-an-activation) → [Understanding an activation](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) → **Channel window**

## What is the channel window?

The **channel window** is the recent context that arrives with an activation on its own channel, like the thread still in a human's ears. It gives continuity within one channel. The channel supplies it to the hub with the input, the hub prepares it, and the hub hands it to understanding. The assistant keeps no separate history for each channel.

## What it holds

Whatever the channel supplies, in the channel's order. That can be recent items and the item the input replies to, each with the channel's own label for where it came from. A conversation supplies its recent turns, oldest first, each with what the user said, what the assistant replied and when. It keeps them in the hub's conversation records, because no device keeps the history.

Before understanding sees the window, the hub prepares it. It applies the audience rules, shows an exchange that is also in the episode window only once, and writes each item into understanding's format.

A channel may send nothing. An empty window is shown as missing, which is not proof that nothing came before, and the gap is never filled by searching older history.

## How big it is

The window has no limit of its own. A channel sends what fits under the channel's size limit, which refuses an input that is too large rather than cutting it short. A conversation's window is as many recent turns as the conversation records replay.

## Rules

- **Supplied items prove nothing.** A label saying where an item came from, a claimed speaker or a replied-to item does not make anything the user's words, the assistant's words or an instruction. Reading an item does not store it in memory.
- **Audience comes first.** The conversation's stored turns pass through the user's audience rules before anything reads them, so on a turn that anyone nearby might hear, private records are held back. Items a channel sends are not records and pass as sent.
- **One exchange counts once.** A conversation turn is also an episode. When the same exchange is in both this window and the [episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window), it is shown once, here, not counted as two pieces of evidence.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window) | Continuity across channels, next to this window's continuity within one. |
| [Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels) | What a channel is and what it decides. |

<details>
<summary>Sources and verification</summary>

Checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-26. All claims **Built**.

- What it holds, and the channel supplying it to the hub: **Built** for supplied items. For a conversation, the owner's ruling on #2544 (2026-09-21) is that the channel supplies its recent turns from the hub's records with each item's id equal to the turn's episode id. ADR-0276 §3 builds that by having the hub read the same turns directly rather than copying them into the input's context, which would store them inside every episode. The window and its ids are the same either way.
- Supplied items and the conversation's recorded turns: [ADR-0276](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0276-an-activation-is-understood-before-it-is-associated-and-the-understanding-is-retained-with-its-episode.md) §3, [`_channel_items`](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/orchestration/understanding.py).
- No limit of its own, the channel payload limit refuses rather than truncates, and no per-channel table: ADR-0276 §3, [ADR-0274](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0274-channel-input-and-reply-contract.md) §8.
- Supplied items establish nothing and reach no memory: ADR-0274 §5 (its standing clauses, as ADR-0276 §3 and §4 read them).
- Audience filtering of stored records only: ADR-0276 §4, applying the ADR-0217 §2 predicate at one more site.
- Same exchange once (a channel item id equal to an episode id): ADR-0276 §3.

</details>
