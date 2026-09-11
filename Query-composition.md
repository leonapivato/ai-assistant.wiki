[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) → [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) → [Web search authorization](https://github.com/leonapivato/ai-assistant/wiki/Web-search-authorization) → **Query composition**

**What may a search query be built from, and what is always kept out?**

The query is the only thing a web search sends. The model composes it from a **supply**: for the configured provider, the owner's message plus what the turn knows, the owner's notes, earlier turns of the conversation and the records retrieval selected; for any destination that is not chosen, the owner's words in this turn and nothing more. Secrets, the credentials and keys the system keeps in Tier 0, never enter a record and so never enter a query.

## Example

Leonardo asks: "find more about that, taking my preferences into account." Against the configured provider the supply carries last week's note about the gravel route and his stored preference for unpaved roads, so the query reads *gravel route Leonberg ferry times unpaved*. Against a destination he never chose, the supply is his sentence alone and the query cannot resolve "that", so it would read something like *find more*, which is why such a search is rarely worth sending.

## How to interpret it

- **Placement does not narrow a query.** A record placed for the owner alone, whether by a derivation, a proposal from the model, or the owner's own guard, is still part of the supply for the configured provider. Placement names the *people* a record may reach, and the provider is not a person the owner shares the house with. Placement keeps its full force on replies and deliveries: the same guarded record stays out of an answer spoken to a wider room.
- **Retrieved records are labelled.** The supply carries each record's provenance, including whether it arrived from outside, so the model composes over facts it can tell apart from the owner's own words.
- **The composer may decline.** The model can answer that no search is needed, or exceed the query length bound; either is a refusal reported in the reply, not a search.
- **The query is what the owner would be shown.** Where a search must ask, the parked question carries this exact string, never a summary.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Web search authorization](https://github.com/leonapivato/ai-assistant/wiki/Web-search-authorization) | Where composition sits in the search's path. |
| [Supplied evidence](https://github.com/leonapivato/ai-assistant/wiki/Supplied-evidence) | What the supply is made of. |
| [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) | Placement and audiences for replies and deliveries. |

<details>
<summary>Sources and verification</summary>

[ADR-0231](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0231-the-planner-asks-for-a-search-the-turns-own-words-compose-it-and-the-results-come-back-as-records.md) §3 (utterance-only composition), [ADR-0238](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0238-a-destination-the-user-chose-may-be-told-what-the-turn-knows-and-the-searching-that-follows-runs-under-a-per-conversation-budget.md) §2–§3 (what a chosen destination may be told), [ADR-0246](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0246-reach-does-not-bind-at-all-on-a-search-bound-to-a-destination-the-user-chose-and-the-supply-type-refuses-no-placement.md) §1–§2 (placement does not bind on a chosen destination; Tier 0 always withheld), ADR-0199 §3 and ADR-0004 (Tier 0). Ratified and implemented; inspected at [7fbc7eac](https://github.com/leonapivato/ai-assistant/commit/7fbc7eac) in `_search_supply` in `src/ai_assistant/orchestration/reads.py` and `ModelBackedQueryComposer` in `src/ai_assistant/planning/composer.py`. The ruling on [#2248](https://github.com/leonapivato/ai-assistant/issues/2248) changes which destinations count as chosen, not what a chosen one may be told.

</details>
