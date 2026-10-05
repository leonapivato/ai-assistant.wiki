[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → **Concurrent activations**

## What happens when two activations overlap?

The [controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) takes each [activation](https://github.com/leonapivato/ai-assistant/wiki/Activations) through its phases on its own, so several can be in progress at once: the user corrects themselves a second after asking, a timer fires while a conversation runs, or two chats ask about the same thing. Every message is taken in when it lands and starts its own activation, and activations run side by side. When a new one changes, cancels or adds to work already running, the older one is stopped and the newer carries on, seeing how far the older got, the way a person who hears "actually, make it Sunday" drops the Saturday plan and goes on from where they were.

## Rules

| Rule | Why |
| --- | --- |
| Understanding judges how a new activation relates to one still running, and a rule acts on the judgment | Unrelated work goes on side by side; "actually Sunday" takes over a booking, "thanks!" does not |
| Taking over and merging are one mechanism: the older activation is stopped, and the newer sees its progress | Nothing is done twice, and nothing the older one finished is lost |
| Activations still in progress are visible beside the episode window, across places, under the same audience rules as episodes | A correction spoken in the kitchen can relate to a request typed in a chat, while a private chat's work stays hidden from a place anyone could overhear |
| Before an action in the world, an activation waits once for the user's inputs that have already arrived but are not yet understood | A correction a second later is not too late, and continued talk cannot hold an action up |
| The user's input outranks timers and events | A timer never overrides what the user just said |
| Concurrent actions lock on the thing being acted on, and recheck it after taking the lock | Two activations cannot book the same thing twice |
| A stopped activation writes nothing new into a place | The user never sees an answer from work that was replaced |

An action already running is not stopped halfway; cancelling it afterwards is a new action.

## One at a time, for now

Until activations run side by side, each place runs one activation at a time: in a chat, that is each conversation. A message that arrives while one runs lands in the place and waits, and is never refused. When the running activation ends, everything waiting is taken in together as one input. This rule belongs to how a place's input is taken in, not to the phases, so moving to side by side changes only that.

## Example

The user asks to book Riverside for Saturday, then a second later types "actually Sunday". Before the booking runs, the first activation waits once for inputs that have arrived but are not yet understood; the second is understood as changing the same work, so the first is stopped and the second carries on, and the Saturday booking never starts.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Stories](https://github.com/leonapivato/ai-assistant/wiki/Stories) | How work that spans activations is held together. |
| [Acting](https://github.com/leonapivato/ai-assistant/wiki/Acting) | The lock and recheck around an action. |
| [Episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window) | Where activations still in progress are shown. |

<details>
<summary>Sources and verification</summary>

Checked against [8fe54b36](https://github.com/leonapivato/ai-assistant/commit/8fe54b36) on 2026-10-05.

- Side by side as the end state, understanding judging the relation and a rule acting on it, the older stopped and the newer seeing its progress, merging and taking over as one mechanism, and what the end state owes first (the lock and recheck, waiting once before an action, a stopped activation writing nothing new): **Ratified, not built**, [ADR-0292](https://github.com/leonapivato/ai-assistant/blob/8fe54b36/docs/adr/0292-a-channel-is-the-spokes-facing-one-thing-and-the-assistants-edge-is-its-own.md) §11:1–§11:4. The lock key is open on [#2586](https://github.com/leonapivato/ai-assistant/issues/2586).
- One activation at a time with waiting messages taken in together: **Built** for the conversation (ADR-0292 §11:4–§11:5, [ADR-0293](https://github.com/leonapivato/ai-assistant/blob/8fe54b36/docs/adr/0293-the-hubs-chat-is-a-hosted-medium-and-a-conversation-keeps-its-own-transcript.md) §6, the chat's reader in `orchestration/chat.py`). Stated per place, enforced where a place's input is taken in so the phases stay the same for every kind of channel: **Direction, not ratified** (owner, 2026-10-05).
- Activations in progress visible across places beside the episode window, under the audience rules: **Direction, not ratified** (owner, 2026-10-05, the phases' pass 0); ADR-0292 §10:4 shows a running activation beside the window of its own place.
- User input outranking timers and events: **Direction, not ratified** (owner, 2026-09-27).
- Stopping an activation: **Built**, [ADR-0297](https://github.com/leonapivato/ai-assistant/blob/8fe54b36/docs/adr/0297-a-stop-is-marked-on-the-activation-and-recorded-where-claims-are-decided.md).

</details>
