[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → **Activations**

**What is an activation, and whose input can direct it?**

An **activation** is one pushed input waking the assistant. When the hub finishes processing it, an **episode** records it: the input, where it came from, any response, and the outcome.

## Push activates, pull does not

**Every pushed input is an activation; a pull never is.** The hub decides when to pull, on its own schedule or during an activation, so a pull cannot start one.

## Authority

**Only you carry authority.** Your own input directs the assistant and answers its approval questions. A channel's identity carries none. Everything else the hub senses is outside content: it can inform a plan but not authorize one, so an action planned over it asks you first and a belief drawn from it waits for your confirmation. An informational event leads to no action at all. [Outside-content lineage](https://github.com/leonapivato/ai-assistant/wiki/Outside-content-lineage) has the details and the one exception, web search.

## Explore deeper

| Page | What you'll understand |
| --- | --- |
| [Understanding an activation](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) | How the hub works out what an input means from its short-term memory, before anything decides what to do about it. |

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels) | Where pushed input arrives. |
| [Outside-content lineage](https://github.com/leonapivato/ai-assistant/wiki/Outside-content-lineage) | How outside content is tracked, and where it makes an action ask. |

<details>
<summary>Sources and verification</summary>

Checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-23.

- Activations and episodes: [ADR-0275](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0275-an-episode-records-one-activation-after-processing-ends.md) and [ADR-0276](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0276-an-activation-is-understood-before-it-is-associated-and-the-understanding-is-retained-with-its-episode.md). The engine reserves an activation for every accepted channel input, informational events included, and records its episode when processing ends.
- Scheduled pulls (the calendar and email readers, jobs in [the scheduler](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/service/scheduler.py)) run outside any activation; pulls a plan asks for run inside one ([Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing)).
- Authority: [ADR-0274](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0274-channel-input-and-reply-contract.md) §2 (identity conveys no authority) and §7 (informational processing takes no action); outside-content lineage and belief confirmation as described on that page.

</details>
