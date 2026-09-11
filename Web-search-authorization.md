[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) → [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) → **Web search authorization**

**When does a web search run on its own, when does it ask the owner first, and what stops it?**

A web search sends a query to an outside provider, so it is the one read whose servicing can disclose something the owner told the assistant. [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) shows where the search sits among the other read kinds; this page opens that one box. The hub decides three things in order: **what the query may be composed from**, **whether it may be sent without asking**, and **what bounds the sending**. The owner's acts set the first two; configuration sets the third.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eNp9VF1P20AQ_Csr89CXoELCRxsqqhIQD0g0EJCoSB82d2t8yvnOvTvHtYD_3vXZ2Gklmhfn1p7dmdmxnxNhJSVTSFJtK5GhC3B3vjTAv5vHZTLXaAw5QL_2kFr-AxWtwBM6kS2Tn7C7ewp3z8vknHxQBoOyBkRmPZkvK_fxdFVDyAhsxU2-LpPXtvNdA3u5ti9wzzNmNi8YEB_8VZKrIXU2j_Ae-8FDZZ30YI2uee52nx_kX-Dq_42qDEOsh9IZWBtb-b7LfRRx1h6u2gMrWkSNgJqNQSMo9tGUBlCGWykfC8KaDTkfhQ8Cz3qBD8zr2gZ2zG2UIHkSUY4KXYPHmmVlg56zQc8FM7iJGoq4AgmW57yNDGQCpBRERjLWGqFgy-CVpIHGRU_jshEU0EhlnuDJoQldq4Z8NKZwdsNg9y86spkxfKbZWwna2mLaguOaQW5tngfEW7RpmHd8wBf4jmMg0DlFnq85DUKwi1CXs4HSbKB0uV1pJM7Z6W9-PeRt2keIfqMIXSSUhwLduvOtNEFppu0rco3HDioVMumwMv1WLocR24XIYvHYBMVIKA17F2dLQqmVaeWwIbHoi-YhQYrvPPWd57HR94ZsG4Y69nznprGjNssdQz9q-KrA8grlGuRDi1zEDN8ytVvypQ4eViRsTuD4wi_RSW_MX7tgZ_LBGfSQ4aaJS7sj2a-zy1-vwodaEw9NldbTHSlSQccjH5xd03Rn_wgnBzgSVlvHp4PDyVhuw-YdLKV0IgaY_Hx8vHf0Bjv-NDncS7dhDz2MxjQeYGJ8NB5g6b7c52nJCJKcXI5K8pfuOWHlefzmSUqR_Ule-QEsg13URnA9uJK4UhYSA50r5Pcl78qvfwCIhbs-)

```mermaid
flowchart TD
    Q["Planner asks for a web search"] --> T{"Destination chosen<br/>by the owner?"}
    T -->|No| U["Compose the query from<br/>the owner's words only"]
    T -->|Yes| K["Compose the query from<br/>what the turn knows"]
    U --> B
    K --> B{"Search allowance<br/>left in this<br/>conversation?"}
    B -->|No| X["Not serviced;<br/>reply says why"]
    B -->|Yes| E{"Query planned over<br/>content fetched<br/>from outside?"}
    E -->|No| G{"Standing grant<br/>covers the provider?"}
    E -->|Yes| C{"Closed loop:<br/>chosen destination and<br/>every outside span this<br/>conversation carries came<br/>from a chosen search?"}
    C -->|Yes| G
    C -->|No| P["Ask the owner:<br/>the exact query is parked<br/>until answered or withdrawn"]
    G -->|No| P
    G -->|Yes| S["Send under the deadline<br/>and the spend ceiling"]
    P -->|Owner says yes| S
    P -->|Owner says no,<br/>withdraws, or it expires| X
    S --> R["Results become records;<br/>the conversation is marked<br/>as having carried outside content"]
    style S fill:#dcfce7,stroke:#16a34a,color:#14532d
    style P fill:#fef3c7,stroke:#d97706,color:#78350f
    style X fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
```

Each diamond is a check the hub makes at the moment the request is built. The yellow box is the one place the owner is asked, and asking never blocks the turn: the reply arrives, says a lookup is waiting, and the question stays open until it is answered, withdrawn, or expires. Green is the only path on which anything leaves the machine.

## How it works

**Destination trust decides what the query may contain.** A provider is *chosen* only where a live record of an owner act says so; nothing else, not a configured account, not a grant, not the model, makes it chosen. Against a provider that is not chosen, the query is composed from the owner's own words in this turn and nothing more. Against a chosen provider, the query may be composed from what the turn knows: the retrieved records and this conversation's earlier turns. Choosing a provider is the owner accepting it as an audience for that material, in the same sense that [placement](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) names the people a record may reach. Placement does not narrow a query to a chosen provider; only the owner's secrets are always withheld from it.

**The conversation's search allowance is spent at admission.** Each conversation may make a bounded number of provider calls. The call is admitted before the query is composed, so a search that is later refused or parked has still spent one. A new conversation starts with a fresh allowance.

**Lineage decides whether the hub may decide alone.** Every search records whether it was planned over content fetched from outside: a page a citation hop followed, a result an earlier search returned. A query planned over such content is one that outside content could have steered, and no standing permission covers it. The one exception is the **closed loop**: the destination is chosen, and every outside span this conversation has ever carried came from a search at a chosen destination. In that case the outside content came from the very provider the query is going to, so steering it there discloses nothing new, and a standing grant may cover the call.

**A standing recipient grant covers the provider, or the owner is asked.** A grant is the owner's recorded decision that this provider may be talked to for this kind of call during a window. Where the grant covers the call and the lineage check passes, the search runs without a question. Otherwise the exact query, byte for byte, is parked as a question. The owner sees the query, the provider, and the sentence that saying yes sends this one lookup and nothing more. Saying yes runs that exact read once; saying no records the refusal; withdrawing or letting it expire sends nothing. Answering yes does not make the provider chosen and does not create a grant.

**Sending is bounded in time and money.** The provider must answer within the configured deadline, and the call must fit the spend ceiling where one is set. Both apply after the owner's answer, and neither refunds the admitted call.

**Results become records, and the conversation remembers.** Records minted by a search join the evidence and carry the provider they came from. The conversation is marked as having carried outside content, and that mark is one-way: once a span from a provider the owner did not choose has entered the conversation, the closed loop cannot open again in it. What outside content can never do is raise the allowance or change the destination.

## Example

Leonardo has chosen his search provider and granted it standing permission. He asks about a bike route he mentioned last week, and the planner wants a search. The query is composed over his earlier note about the route, the allowance admits the call, the conversation has carried nothing from outside, and the grant covers the provider: the search runs and the reply cites the results.

Two turns later he pastes a link, the hub fetches the page, and he asks for more. The next search is planned over that page. The page came from a site he never chose, so the closed loop is shut for this conversation, and the hub parks the query: *"Search 'gravel route Leonberg ferry times' at your search provider? Saying yes sends this one lookup."* He answers yes from the terminal or the browser; the search runs once. Had he ignored it, the question would have expired without sending anything.

Across the hall, Leonardo's roommate asks the house assistant the same question. The roommate has chosen no provider, so the query is composed from the roommate's words alone, and Leonardo's note about the route is never part of it.

## Open design question

On a store that already holds records fetched in earlier conversations, retrieval can bring one of them into the first turn of a fresh conversation. Under the rule above that span shuts the closed loop before any search has run, so the owner is asked on every search planned over outside content even at a chosen provider. Whether the closed loop should look only at spans this conversation itself introduced, or should not apply at all on a chosen and granted provider, is under review in [#2248](https://github.com/leonapivato/ai-assistant/issues/2248). This page describes the rule as ratified; the issue carries the proposal.

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) | How a ruling is recorded and answered for actions in general. |
| [Confirmation](https://github.com/leonapivato/ai-assistant/wiki/Confirmation) | What the owner is shown before answering. |
| [Supplied evidence](https://github.com/leonapivato/ai-assistant/wiki/Supplied-evidence) | Where search results go once they are records. |

<details>
<summary>Sources and verification</summary>

Governing clauses and implementation inspected at [7fbc7eac](https://github.com/leonapivato/ai-assistant/commit/7fbc7eac), on 2026-09-11. Source review against the ratified ADRs and the servicing path; not an end-to-end test.

- **Destination trust and what the query may contain:** [ADR-0238](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0238-a-destination-the-user-chose-may-be-told-what-the-turn-knows-and-the-searching-that-follows-runs-under-a-per-conversation-budget.md) §1–§3, [ADR-0242](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0242-the-act-that-trusts-a-destination-has-its-own-surface-and-a-search-that-did-not-happen-is-explained-in-the-reply.md) §1 (the choosing act), [ADR-0246](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0246-reach-does-not-bind-at-all-on-a-search-bound-to-a-destination-the-user-chose-and-the-supply-type-refuses-no-placement.md) §1–§2 (placement does not narrow the query; secrets always withheld). Checked against `SearchFooting.trusted` and `_search_supply` in `src/ai_assistant/orchestration/reads.py`.
- **Allowance:** ADR-0238 §8–§9; `SearchFooting.admit`.
- **Lineage and the closed loop:** [ADR-0181](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0181-an-egress-call-records-whether-it-was-planned-over-external-content.md) §5; ADR-0238 §5 (four conditions), §8 (the one-way mark), §15 (the negative arm). Checked against `ThresholdActionPolicy.decide` in `src/ai_assistant/permissions/policy.py`.
- **Grants and the question:** [ADR-0193](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0193-a-standing-recipient-grant-is-a-user-act-on-a-canonical-destination-set-and-never-covers-a-call-planned-over-external-content.md), [ADR-0235](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0235-the-establishing-act-rides-an-answer-to-a-confirmation-live-or-recorded-and-a-refused-search-reaches-the-user-as-history-and-not-as-work.md), [ADR-0244](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0244-a-confirm-on-a-search-parks-as-a-durable-question-and-the-answer-runs-that-exact-read-once.md) §1, §6–§7, §9–§11, §13. Checked against `SearchServicer.service` and `_park`.
- **Deadline and spend:** [ADR-0241](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0241-the-search-seam-is-handed-the-deadline-it-runs-under-and-an-expiry-is-an-outcome-of-its-own.md) §1; ADR-0194 §3–§4; `WebSearchEgress.search` in `src/ai_assistant/tools/web_search.py`.
- **Unresolved:** the closed loop's third condition on a store with prior outside content, [#2212](https://github.com/leonapivato/ai-assistant/issues/2212) and [#2248](https://github.com/leonapivato/ai-assistant/issues/2248); a parked question whose request was closed-loop, [#2232](https://github.com/leonapivato/ai-assistant/issues/2232). The wiki explains the ratified rule and does not amend it.

</details>
