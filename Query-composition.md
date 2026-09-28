[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → [Authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) → [Web search authorization](https://github.com/leonapivato/ai-assistant/wiki/Web-search-authorization) → **Query composition**

**What may a search query be built from, and what is always kept out?**

The query is the only thing a web search sends. The model composes it from a **supply**: the owner's message plus what the activation knows, the owner's notes, earlier turns of the conversation and the records retrieval selected. Secrets, the credentials and keys the system keeps in Tier 0, never enter a record and so never enter a query.

## Example

Leonardo asks: "find more about that, taking my preferences into account." The supply carries last week's note about the gravel route and his stored preference for unpaved roads, so the query reads *gravel route Leonberg ferry times unpaved*. Before the provider was accepted as an audience, the supply was his sentence alone and the query could not resolve "that"; it would have read something like *find more*.

## How to interpret it

- **Placement does not narrow a query.** A record placed for the owner alone, whether by a derivation, a proposal from the model, or the owner's own guard, is still part of the supply. Placement names the *people* a record may reach, and the provider is not a person the owner shares the house with. Placement keeps its full force on replies and deliveries: the same guarded record stays out of an answer spoken to a wider room.
- **The composer sees content, not provenance.** The supply is rendered to the model as the owner's words plus each record's text; where a record came from is not in the prompt. The model cannot tell a fact that arrived from outside from one the owner wrote. Giving the composer provenance would be a change of its own.
- **The composer may decline.** The model can answer that no search is needed, or exceed the query length bound; either is a refusal reported in the reply, not a search.
- **The query is what the owner would be shown.** Where a search must ask, the question carries this exact string, never a summary.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Web search authorization](https://github.com/leonapivato/ai-assistant/wiki/Web-search-authorization) | Where composition sits in the search's path. |
| [Supplied evidence](https://github.com/leonapivato/ai-assistant/wiki/Supplied-evidence) | What the supply is made of. |
| [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) | Placement and audiences for replies and deliveries. |

<details>
<summary>Sources and verification</summary>

[ADR-0231](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0231-the-planner-asks-for-a-search-the-turns-own-words-compose-it-and-the-results-come-back-as-records.md) §3 (utterance-only composition), [ADR-0238](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0238-a-destination-the-user-chose-may-be-told-what-the-turn-knows-and-the-searching-that-follows-runs-under-a-per-conversation-budget.md) §2–§3 (what a chosen destination may be told), [ADR-0246](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0246-reach-does-not-bind-at-all-on-a-search-bound-to-a-destination-the-user-chose-and-the-supply-type-refuses-no-placement.md) §1–§2 (placement does not bind on a chosen destination; Tier 0 always withheld), ADR-0199 §3 and ADR-0004 (Tier 0). Ratified and implemented; inspected at [7fbc7eac](https://github.com/leonapivato/ai-assistant/commit/7fbc7eac) in `_search_supply` in `src/ai_assistant/orchestration/reads.py` and `ModelBackedQueryComposer` in `src/ai_assistant/planning/composer.py`. [ADR-0247](https://github.com/leonapivato/ai-assistant/blob/4a111465/docs/adr/0247-the-configured-web-search-provider-is-the-destination-the-owner-chose-and-the-recipient-they-granted-and-the-call-budget-is-removed.md) §1 makes the configured provider the chosen one; ADR-0231 §3's words-only composition then has no remaining instance for search.

- Controller direction (owner, 2026-09-27): **Direction, not ratified.** The page moved under Authorizing; "turn" is now "activation"; the question a search asks lives in its story rather than as a parked record, superseding [ADR-0244](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0244-a-confirm-on-a-search-parks-as-a-durable-question-and-the-answer-runs-that-exact-read-once.md) once ratified.
- Left open by the direction: whether the composer is shown the origin mark that digesting's records keep (this page keeps the ratified "content, not provenance"), and whether "outside content decides whether, never what" limits what outside content may steer into a query.

</details>
