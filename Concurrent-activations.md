[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → **Concurrent activations**

## What happens when two activations overlap?

The [controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) takes each [activation](https://github.com/leonapivato/ai-assistant/wiki/Activations) through its phases on its own, so several can be in progress at once: the user corrects themselves a second after asking, a timer fires while a conversation runs, or two chats ask about the same thing. A few rules keep them from contradicting each other without making one wait on the other longer than it must.

## Rules

| Rule | Why |
| --- | --- |
| Activations still in progress, with their effects, are visible on every channel | A newer activation can see and relate to one that has not finished |
| Before an action in the world, an activation waits once for the user's inputs that have already arrived but are not yet understood | A correction a second later is not too late, and continued talk cannot hold an action up |
| A newer input takes over only when it changes or cancels the same story's work | "Actually Sunday" takes over a booking; "thanks!" does not |
| The user's input outranks timers and events | A timer never overrides what the user just said |
| Concurrent actions lock on the thing being acted on, and recheck it after taking the lock | Two activations cannot book the same thing twice |

An action already running is not stopped halfway; cancelling it afterwards is a new action.

## Example

The user asks to book Riverside for Saturday, then a second later types "actually Sunday". Before the booking runs, the first activation waits once for inputs that have arrived but are not yet understood; the second is understood as changing the same story's work, so it takes over, and the Saturday booking never starts.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Stories](https://github.com/leonapivato/ai-assistant/wiki/Stories) | How "the same story's work" is known. |
| [Acting](https://github.com/leonapivato/ai-assistant/wiki/Acting) | The lock and recheck around an action. |

<details>
<summary>Sources and verification</summary>

Checked against [851200b5](https://github.com/leonapivato/ai-assistant/commit/851200b5) on 2026-09-28.

- Every rule on this page: **Direction, not ratified** (owner, 2026-09-26 and 2026-09-27, refined through scenario stress tests). The lock key is open on [#2586](https://github.com/leonapivato/ai-assistant/issues/2586).

</details>
