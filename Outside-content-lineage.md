[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → [Authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) → **Outside-content lineage**

**What does "planned over outside content" record, and where does it make a call ask?**

Every outbound call records whether the activation that planned it had read content from outside: a result an earlier search returned, a page a citation hop followed, a message a reader brought in. Such content could have steered the call, so the general rule is that no standing permission covers a call planned over it: the owner is asked, once, about that call. The one exception is a web search to the configured provider, where the rule does not bind. That is an accepted disclosure, not a harmless one: outside content may steer which of the owner's eligible notes appear in the next query, and the query goes without a question. Configuring the provider is the act that accepts it. Outside content can never change a call's destination. More broadly, outside content decides whether, never what, where or to whom, and a call that can choose actions never reads raw outside content: it sees only understanding's and digesting's records of it, which keep the mark of where it came from.

## Example

Leonardo's first search returns three results. His next question is planned over the evidence digested from them, so the next search records that it was planned over outside content. It goes to the configured provider, so it runs without a question. Later, sending an email that was drafted over the same results is a different call to a different destination: that one asks, and the owner sees the exact message before it goes.

## How to interpret it

- **The fact is recorded, not judged.** The record says the turn had outside content in view, not that the content was hostile. It travels with the call into the audit trail and with the results into memory, where a belief derived over outside content cannot be committed without the owner's confirmation.
- **Where it binds.** Every other outbound call: an email today, a fetched page when fetching exists. There the owner's yes is required and no grant substitutes.
- **A second check rides with it.** Beside lineage, the policy also records whether the query was composed over stored records at all, called coverage; a query built over the owner's notes could not use a standing grant unless the closed loop held, even with no outside content in view. For a search to the configured provider both checks are retired together; retiring one alone would change nothing.
- **Where it does not.** A search to the configured provider. The earlier design let such a search skip the question only in a "closed loop", a conversation that had only ever carried content from that same provider, tracked by a one-way flag that any other outside content shut for good. That condition is retired for search and kept for other outbound calls.
- **What it never covers.** Changing where a call goes. The destination is fixed before the ruling and cannot move after it.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Web search authorization](https://github.com/leonapivato/ai-assistant/wiki/Web-search-authorization) | The search's path where this rule is exempt. |
| [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) | How a call that must ask is ruled and answered. |

<details>
<summary>Sources and verification</summary>

[ADR-0181](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0181-an-egress-call-records-whether-it-was-planned-over-external-content.md) §5 (the lineage floor at the egress ruling point), ADR-0106 §6 (the memory-side ceiling), [ADR-0238](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0238-a-destination-the-user-chose-may-be-told-what-the-turn-knows-and-the-searching-that-follows-runs-under-a-per-conversation-budget.md) §5 (the four closed-loop conditions) and §8 (the one-way flag). Ratified today. [ADR-0247](https://github.com/leonapivato/ai-assistant/blob/4a111465/docs/adr/0247-the-configured-web-search-provider-is-the-destination-the-owner-chose-and-the-recipient-they-granted-and-the-call-budget-is-removed.md) §3–§4 (ratified 2026-09-12) retire §5's third condition and §8's flag for a search at the configured provider and leave ADR-0181 §5 binding everywhere else; [#2212](https://github.com/leonapivato/ai-assistant/issues/2212) is decided by it. Inspected at [7fbc7eac](https://github.com/leonapivato/ai-assistant/commit/7fbc7eac) in `ThresholdActionPolicy.decide` in `src/ai_assistant/permissions/policy.py`.

- Controller direction (owner, 2026-09-27): **Direction, not ratified.** The page moved under Authorizing. The rule extends from destination to what, where and to whom (outside content decides only whether), and a call that can choose actions reads only understanding's and digesting's records, which keep their origin mark; "turn" is now "activation". Once ratified this would extend ADR-0181 §5 beyond the egress ruling point.
- Left open by the direction: how the search exception of ADR-0247 §§3–4, which lets outside content steer which notes enter a query, sits with "never what"; the page keeps the ratified exception.

</details>
