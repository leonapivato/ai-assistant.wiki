[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) → [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) → [Web search authorization](https://github.com/leonapivato/ai-assistant/wiki/Web-search-authorization) → **Parked lookup**

**What happens to a search that must ask the owner first?**

A parked lookup is a search whose ruling needs the owner's answer, held as a durable question rather than dropped. The hub writes the exact query, the provider and the recorded ruling to the conversation, sends nothing, and answers the turn without the search; the reply says a lookup is waiting. The owner later answers yes or no, or withdraws the question, from the terminal or the browser. Yes runs that exact read once. The question expires on its own if left.

## Example

*"Search 'gravel route Leonberg ferry times' at your search provider? Saying yes sends this one lookup."* Leonardo sees the query byte for byte, with the provider named. He answers yes; the search runs once and its results are folded into the conversation. Had he answered the same question a second time, nothing would be sent: a question is settled once. Had he ignored it for a day, it would have expired, clearing its content.

## How to interpret it

- **One open question per conversation.** A second search that would also ask while one is open writes no question; the reply says one is already waiting. This keeps questions from piling up and keeps two turns, or two hubs over one store, from parking against the same conversation.
- **The turn is never blocked.** Parking is not the same as the turn waiting: the answer arrives, and the lookup is offered beside it.
- **Yes sends exactly the parked bytes.** If the request the answer would run no longer matches what was approved, because the provider changed or the ruling no longer holds, the answer is refused with the reason rather than run.
- **What still asks, after the rulings.** A search to a provider whose per-call price the deployment never declared, a search that trips a raised risk threshold, and any search to a destination that is not the configured provider. On an ordinary deployment a search to the configured provider does not park.
- **Withdrawing records no answer.** It closes the question without a ruling; a withdrawal after the read was already dispatched cancels the read and reports what happened.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Web search authorization](https://github.com/leonapivato/ai-assistant/wiki/Web-search-authorization) | Where parking sits in the search's path. |
| [Confirmation](https://github.com/leonapivato/ai-assistant/wiki/Confirmation) | What the owner is shown for any question. |

<details>
<summary>Sources and verification</summary>

[ADR-0244](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0244-a-confirm-on-a-search-parks-as-a-durable-question-and-the-answer-runs-that-exact-read-once.md) §1 (the park), §3 (one open park, expiry, deletion), §6–§7 (the answer runs the exact bytes), §9 (answer outcomes), §11 (withdrawal), §13 (what the surfaces show). Ratified and implemented; inspected at [7fbc7eac](https://github.com/leonapivato/ai-assistant/commit/7fbc7eac) in `SearchServicer` in `src/ai_assistant/orchestration/reads.py` and `SqliteParkedReads` in `src/ai_assistant/permissions/parked_reads.py`. One open item: a question whose request was closed-loop cannot yet be answered ([#2232](https://github.com/leonapivato/ai-assistant/issues/2232)); the ruling on [#2248](https://github.com/leonapivato/ai-assistant/issues/2248) records that fact with the request so it can.

</details>
