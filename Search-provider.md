[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) → [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) → [Web search authorization](https://github.com/leonapivato/ai-assistant/wiki/Web-search-authorization) → **Search provider**

**What does "search provider" mean, and what does configuring one accept?**

The search provider is the one outside service the hub sends web-search queries to: an origin, a connected account and a credential the owner set up when deploying the hub. Configuring it is the owner's act of choosing it. From then on the provider is a **chosen destination**, an audience the owner accepts for what the assistant knows, and a **granted recipient**, a party the assistant may call without asking each time. Removing the configuration revokes both.

## Example

Leonardo sets the search origin, the connection id and the API key in the hub's environment. The next search composes its query over his notes and runs without a question. Months later he switches providers: he replaces the three values, and the new provider is chosen and granted in the same act. He never records a separate choosing or granting decision for either.

## How to interpret it

- **One provider, chosen by configuration.** This is the one place in the system where configuring a destination counts as choosing it. The reason is that there is exactly one search provider, the owner set it up with their own credential, and what it receives is a query string. Everywhere else a destination becomes chosen only by a recorded owner act pointing at a specific decision.
- **A site a search returns is not chosen.** Result records name the pages they came from; none of those pages is a destination the owner accepted. When fetching a returned page exists, the general choosing act applies to it, and so do the rules this provider is exempt from.
- **Chosen changes what the query may contain; granted changes whether it asks.** The two facts ride on one act here, but they answer different questions, and [Query composition](https://github.com/leonapivato/ai-assistant/wiki/Query-composition) and [Search bounds](https://github.com/leonapivato/ai-assistant/wiki/Search-bounds) explain each.
- **The operator and the owner are one person here.** Where they differ, configured-means-chosen lets the operator decide the user's audience. The corpus treats the model provider the same way today; if the split ever matters it is a question for destinations that are not configured.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Web search authorization](https://github.com/leonapivato/ai-assistant/wiki/Web-search-authorization) | Where this fact enters the search's path. |
| [Query composition](https://github.com/leonapivato/ai-assistant/wiki/Query-composition) | What a chosen provider may be told. |

<details>
<summary>Sources and verification</summary>

Intended design per the owner's ruling of 2026-09-11 on [#2248](https://github.com/leonapivato/ai-assistant/issues/2248), not yet ratified. Today [ADR-0238](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0238-a-destination-the-user-chose-may-be-told-what-the-turn-knows-and-the-searching-that-follows-runs-under-a-per-conversation-budget.md) §1 rules that configuration never chooses, [ADR-0242](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0242-the-act-that-trusts-a-destination-has-its-own-surface-and-a-search-that-did-not-happen-is-explained-in-the-reply.md) §1 gives the choosing act its own command, and [ADR-0193](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0193-a-standing-recipient-grant-is-a-user-act-on-a-canonical-destination-set-and-never-covers-a-call-planned-over-external-content.md) §3 requires a separate standing grant with a window. The ruling amends all three for the web-search provider only. Configuration inspected at [7fbc7eac](https://github.com/leonapivato/ai-assistant/commit/7fbc7eac): `web_search_origin`, `web_search_connection` and the credential in `core/config.py`.

</details>
