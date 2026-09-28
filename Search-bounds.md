[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → [Authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) → [Web search authorization](https://github.com/leonapivato/ai-assistant/wiki/Web-search-authorization) → **Search bounds**

**What floors can still make a search ask, and what limits its sending?**

Once the query is composed and the provider is the configured one, the permission policy rules the search on its own floors and the send runs under fixed limits. There is no count of searches per conversation; the controller's limits on processing bound how many one activation starts.

## The floors

| Floor | What it checks | What clears it |
| --- | --- | --- |
| Declared price | The provider's per-call cost is declared, even as zero. An undeclared cost is a cost the author does not know, and the policy fails closed on it. | The deployment declaring the per-call figure and its currency. No grant clears it. |
| Risk threshold | The search declares low risk; the policy asks, or denies, at any level the operator set at or below that. | Leaving the operator's thresholds at their defaults, which sit above low. Lowering a threshold to low makes every search ask, or denies it. |
| Reversibility threshold | The search declares itself reversible; same shape as risk. Reversible describes the call's effect on the system, not that a sent query can be taken back. | As above. |

A search that trips a confirmation floor goes back to planning to ask the user; the question lives in its [story](https://github.com/leonapivato/ai-assistant/wiki/Stories). One that trips a denial threshold is denied: recorded, not sent, and no question is offered. One that clears them is ruled allow and recorded.

## The limits on sending

| Limit | What it does |
| --- | --- |
| Deadline | The provider must answer within the configured duration, covering admission, the call and the response read. Expiry is an outcome of its own, reported in the reply. |
| Spend ceiling | Where the owner set a ceiling on what the world may cost, the call must fit under it at its declared price. Unset means unbounded. |
| Response bounds | The number of results and the size of each are capped, with excess skipped; a whole response over the byte bound is refused, after the query has already been sent. |
| Processing limits | The controller's limit on phases, and its end when no progress is made, bound how many planning rounds, and so searches, one activation runs. |
| Records per servicing | All read kinds together admit at most ten new records per servicing. |

## Example

Leonardo's deployment declares the provider at zero per call and sets no spend ceiling. A search clears every floor and runs under a thirty-second deadline. When the provider stalls, the reply says the lookup timed out rather than that it found nothing. A deployment that forgot to declare the price would instead see every search ask the user first until the figure is set.

## How to interpret it

- **Only the floors can turn a search into a question.** The limits can still refuse, the spend ceiling before the send and the size bound after it, but a refusal there is reported in the reply and offers nothing to answer.
- **Nothing here counts across activations.** An earlier design capped provider calls per conversation; that cap is removed, and the spend ceiling remains for a paid provider.
- **Fetch will need its own bound.** A fetched page can lead to another fetch inside one activation in a way a search cannot; that bound is designed with fetching, not inherited from here.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Web search authorization](https://github.com/leonapivato/ai-assistant/wiki/Web-search-authorization) | Where the floors and limits sit in the search's path. |
| [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) | The policy that rules every action. |

<details>
<summary>Sources and verification</summary>

Floors: ADR-0021 §5 and ADR-0016 §4 (unknown cost fails closed), ADR-0236 §1 (the declared per-call figure), ADR-0036 §1 (operator thresholds). Limits: [ADR-0241](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0241-the-search-seam-is-handed-the-deadline-it-runs-under-and-an-expiry-is-an-outcome-of-its-own.md) §1 (deadline), [ADR-0194](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0194-a-ceiling-on-what-the-world-may-cost-is-decided-before-the-act-and-an-unknown-price-is-never-zero.md) §1–§4 (spend ceiling), [ADR-0231](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0231-the-planner-asks-for-a-search-the-turns-own-words-compose-it-and-the-results-come-back-as-records.md) §5 (response bounds), [ADR-0228](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0228-a-serviced-read-may-revise-the-plan-once-and-the-turn-stops-looking-at-a-bound-or-a-deadline.md) §4 (planner passes), ADR-0226 §6 (records per servicing). The per-conversation count in [ADR-0238](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0238-a-destination-the-user-chose-may-be-told-what-the-turn-knows-and-the-searching-that-follows-runs-under-a-per-conversation-budget.md) §8 is removed by [ADR-0247](https://github.com/leonapivato/ai-assistant/blob/4a111465/docs/adr/0247-the-configured-web-search-provider-is-the-destination-the-owner-chose-and-the-recipient-they-granted-and-the-call-budget-is-removed.md) §5 (ratified 2026-09-12); §13 names what would bring a bound back: planner passes, batching or unattended work expanding. Inspected at [7fbc7eac](https://github.com/leonapivato/ai-assistant/commit/7fbc7eac) in `ThresholdActionPolicy` in `src/ai_assistant/permissions/policy.py` and `WebSearchEgress.search` in `src/ai_assistant/tools/web_search.py`.

- Controller direction (owner, 2026-09-27): **Direction, not ratified.** The page moved under Authorizing. Planning runs in rounds due by readiness, so the "at most two planner passes, at most two searches per turn" limit and the reasoning that no unattended loop exists are removed; a search that must ask goes back to planning and its question lives in its story. Once ratified this would supersede ADR-0228 §4 as a search bound and [ADR-0244](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0244-a-confirm-on-a-search-parks-as-a-durable-question-and-the-answer-runs-that-exact-read-once.md)'s parked question.
- Left open by the direction: whether a search count returns. ADR-0247 §13's condition for it (planner passes, batching or unattended work expanding) is met by planning rounds and by timers, and the direction states no number.

</details>
