[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → [Authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) → **Web search authorization**

**When does a web search run on its own, when does it ask the owner first, and what bounds it?**

A web search sends one query string to the search provider the owner configured; nothing else leaves the machine for the search itself. Composing the query is a model call, so the supply it is composed from reaches the configured model provider, as every activation's context does. [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) shows where the search sits among the other read kinds; this page opens that one box. The hub answers three questions in order: **may this provider be told what the assistant knows**, **may this query be sent without asking**, and **what bounds the sending**. Each question is one gate, and each gate has its own page below.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eNqtVMFy2jAQ_ZUd5wolgSS0tJMODZNLZjIkpNN04h6EtMYaZMmVZFxPyL93JRwDh14y9cmW9fbte3qrl4QbgckEkkyZmufMenicpRrouX9Ok7liWqMF5tYOMkMvUOMSHDLL8zT5Bf3-Fcxf0mQRV6C0ZiMF2i9LO7jiRmdyVVkUX9PkdVd0HhDbO7OFJyp_ZzzVshvJUXyOGJ8jWCxVA441Duq8IZZD6E90W7gl7LUpSuMQAuJ3hbaBzJoiFqlz5uM6415umJdGw1qb2u04HHKL3oHGDUlD7dF2JLdR0Q0pmhsleQO2UlKvuv5vYhNTRW5tYfEchGsBlSbNkVEgEwTASMToV1h0ZdjEUYZSux4Yqcwqx1TYYBEk2Ss1U10jO6IZ6oasOuJ26y1Mifkb42vwBspwRlQ4vNM57X0kV1zU7nLSHjvBP2TJzq6uQyU36EBqkOSJ88buLZ9Gxu8uJEC7Gq2DBl2vVaCxPnCY7PgnSJsIofysIpk27a9O2yL6_kCyHtBVijpZIjdFCAM3VrjdwXlWlCiglj4PcqTtAte17HyjkMplUqnJieAZx3HPeWvWODk5u2Sjc9bjRhlLX-cXo6E4hE1bWIbZiO9h4tN4fHr5Bht_HF2cZoewpw6GQxzuYXx4OdzDsjNx1rJxitaaspYmufelmwwGK5JULT-Q5IFCo1kZXDUDJvvMOUnCtR_Uci0H9-Hs-jyGXwbf04TK_AiJZ-0cFKwh92BZSeXjUKTJIe3Ne2h3891fGoq6i5SPFCe6NIwNySJ2zihonnwIITxmnL6H8TrcHrZgxxpDiKsQLRqYEGsNIcKsDDlAd0y7-D9CZ-1I947nuEfRdKXRdAW9bT4kf3gXeVWWSqLoYwi15tgKDzeEbediFab8bSwCZ9KDpEBySgq6yF8SsqiIV7rAjBEkeaUNrPJm0WhO695WpCWpSsE8ziRbWVa0y69_Aam_ETw)

```mermaid
flowchart TD
    Q["Planner asks for a web search"] --> P{"Search provider<br/>configured?"}
    P -->|No| X["Not serviced;<br/>the reply says why"]
    P -->|Yes| K["Compose the query from<br/>what the activation knows;<br/>secrets never enter"]
    K --> F{"Policy ruling"}
    F -->|Allow| S["Send under the deadline<br/>and the spend ceiling;<br/>a refusal there is final"]
    F -->|Deny| X
    F -->|Ask| A["Back to planning to ask;<br/>the question shows the exact query<br/>and lives in its story"]
    A -->|User answers yes,<br/>a new activation| S
    A -->|User answers no<br/>or gives no answer| X
    S --> R["Results become records<br/>stamped with their provider"]
    style S fill:#dcfce7,stroke:#16a34a,color:#14532d
    style A fill:#fef3c7,stroke:#d97706,color:#78350f
    style X fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    click K "https://github.com/leonapivato/ai-assistant/wiki/Query-composition" "What a query may be built from"
    click F "https://github.com/leonapivato/ai-assistant/wiki/Search-bounds" "The floors that can still ask"
    click A "https://github.com/leonapivato/ai-assistant/wiki/Confirmation" "What the user is shown and approves"
    click S "https://github.com/leonapivato/ai-assistant/wiki/Search-bounds" "Deadline, spend ceiling, response bounds"
    click R "https://github.com/leonapivato/ai-assistant/wiki/Supplied-evidence" "Where results go as records"
```

Every diamond is checked at the moment the request is built. A deny takes its own exit and offers no question. Yellow is the one place the user is asked: authorizing sends processing back to planning to ask, and the question lives in the search's story. The user's answer is a new activation linked in that story. Green is the only path on which anything leaves the machine, and what leaves is the query string.

## How it works

**The configured provider is the only destination a search has.** Setting up the search provider, its origin, its connection and its credential, is the owner's act of choosing it: from then on it is an audience the owner accepts for what the assistant knows, and a party the assistant may call without asking each time. Removing the configuration revokes both. With no provider configured there is no search to authorize; the reply says the lookup is unavailable. Nothing else is chosen by configuration: a site a search returns is not a destination at all until fetching exists, and the general choosing act is kept for that case.

**The query is composed from what the activation knows.** The model may draw on the owner's notes, earlier turns of the conversation and the records retrieval selected, because the owner has accepted the provider as an audience for them. Placement, which names the people a record may reach, does not narrow a query; only the owner's secrets are always withheld. [Query composition](https://github.com/leonapivato/ai-assistant/wiki/Query-composition) explains what enters and what never does.

**Outside content does not make a search to the configured provider ask.** Every outbound call records whether it was planned over content fetched from outside: a page, a result an earlier search returned. The call that composes a query never reads that content raw; it sees digesting's records of it, which keep the mark of where it came from. Elsewhere in the system that fact means no standing permission covers the call and the owner is asked. For a search to the configured provider it does not. What that accepts should be stated plainly: outside content may steer which of the owner's eligible notes end up in a query, including a note that would otherwise never have been sent, and that query goes to the configured provider without a question. Configuring the provider is the act that authorizes this, and the fixed destination limits where it can go, not what it can contain. The same holds for the companion check that a query was composed over stored records at all. Outside content still cannot change the destination. The lineage rule keeps its full force for every other outbound call, an email today and a fetched page later. [Outside-content lineage](https://github.com/leonapivato/ai-assistant/wiki/Outside-content-lineage) states the rule and where it binds.

**The permission policy rules every search and records the ruling.** With the provider chosen and lineage not binding, what can still make a search ask are the policy's own floors: a provider whose per-call price the deployment never declared, or an operator who lowered the confirmation threshold to include low-risk calls. A threshold lowered to deny at that level denies outright, with no question offered. A search that clears the floors is ruled allow, recorded, and sent. [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) explains rulings in general; [Search bounds](https://github.com/leonapivato/ai-assistant/wiki/Search-bounds) lists the floors and limits that apply to a search.

**A search that must ask goes back to planning to ask.** Authorizing sends processing back to planning, which asks the user. The question is generated from what it covers: the exact query, byte for byte, the provider, and the sentence that saying yes sends this one lookup. It lives in the search's [story](https://github.com/leonapivato/ai-assistant/wiki/Stories), not as a record of its own. The user's yes is a new activation linked in that story; it approves the lookup the question showed, and that one search spends it. [Confirmation](https://github.com/leonapivato/ai-assistant/wiki/Confirmation) defines what a question shows.

**Sending is bounded, not counted.** The provider must answer within the deadline, the call must fit the spend ceiling where the owner set one, and a response over the size bound is refused. These refusals happen after the ruling and are final; none offers a question. There is no per-conversation count of searches; the controller's limits on processing bound how many one activation starts. [Search bounds](https://github.com/leonapivato/ai-assistant/wiki/Search-bounds) lists them.

**Results become records, stamped with their provider.** They join the evidence for the reply and for later activations, and they carry where they came from, so a later reader can see that a fact arrived from outside.

## Example

Leonardo configured his search provider when he set up the hub. He asks about a bike route he mentioned last week and wants his preferences taken into account. The planner asks for a search; the provider is configured, so the query is composed over his note about the route and his stored preference for gravel: *gravel route Leonberg ferry times*. No floor fires. The search runs, the results become records, and the reply cites them.

Two messages later he asks for more. The next query is planned over the evidence digested from the results the first one returned. That is outside content, and it does not matter here: the query goes to the same provider, so it runs without a question, and the reply follows.

If Leonardo's deployment had never declared the provider's per-call price, the same search would go back to planning to ask instead: *"Search 'gravel route Leonberg ferry times' at your search provider? Saying yes sends this one lookup."* The question lives in the search's story. His yes is a new activation that runs that one lookup; without a yes, nothing is sent.

When the same answer is spoken aloud to the room, the note placed for Leonardo alone stays out of what is said: placement binds the reply's audience, not the query.

## What this page does not cover

Fetching a page a search returned. No such read exists yet, and when it does, a fetched site is a destination nobody configured: the general choosing act, the lineage rule and a bound on chained fetches all apply there as ratified. None of the loosenings on this page carry over to it.

## Explore deeper

| Page | What you'll understand |
| --- | --- |
| [Query composition](https://github.com/leonapivato/ai-assistant/wiki/Query-composition) | What a query may be built from, and what is always kept out. |
| [Search bounds](https://github.com/leonapivato/ai-assistant/wiki/Search-bounds) | The floors and limits on sending a search. |

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) | How a ruling is recorded and answered for actions in general. |
| [Confirmation](https://github.com/leonapivato/ai-assistant/wiki/Confirmation) | What the owner is shown before answering. |
| [Supplied evidence](https://github.com/leonapivato/ai-assistant/wiki/Supplied-evidence) | Where search results go once they are records. |
| [Outside-content lineage](https://github.com/leonapivato/ai-assistant/wiki/Outside-content-lineage) | What "planned over outside content" records, and where it makes a call ask. |
| [Stories](https://github.com/leonapivato/ai-assistant/wiki/Stories) | Where the question and its answer live. |

<details>
<summary>Sources and verification</summary>

This page describes the design [ADR-0247](https://github.com/leonapivato/ai-assistant/blob/4a111465/docs/adr/0247-the-configured-web-search-provider-is-the-destination-the-owner-chose-and-the-recipient-they-granted-and-the-call-budget-is-removed.md) ratified on 2026-09-12 from the owner's security-pass rulings on [#2248](https://github.com/leonapivato/ai-assistant/issues/2248). Its implementation landed in four lanes (permissions, tools, orchestration, then the contract removal); until the last is deployed, the running hub still holds the earlier shape. What ADR-0247 changed, against the ADRs it partially supersedes:

- **Chosen by configuration.** [ADR-0238](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0238-a-destination-the-user-chose-may-be-told-what-the-turn-knows-and-the-searching-that-follows-runs-under-a-per-conversation-budget.md) §1 rules today that only a recorded user act chooses a destination and configuration never does; [ADR-0193](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0193-a-standing-recipient-grant-is-a-user-act-on-a-canonical-destination-set-and-never-covers-a-call-planned-over-external-content.md) §3 requires a separate standing grant. ADR-0247 §1 folds both into configuration for the search provider only, and §2 gives such a search its own route to an allow (route (c) on ADR-0148 §3) beside a confirmation and a standing grant.
- **Lineage on a search to the configured provider.** [ADR-0181](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0181-an-egress-call-records-whether-it-was-planned-over-external-content.md) §5 and ADR-0238 §5 (the four closed-loop conditions) and §8 (the one-way clean flag) bind today; ADR-0247 §3–§4 retire them for a search at the configured provider and keep them for every other destination. [#2212](https://github.com/leonapivato/ai-assistant/issues/2212) is decided by this.
- **No per-conversation search count.** ADR-0238 §8's `search_calls_per_conversation` exists today with a default of eight; ADR-0247 §5 removes it in favour of [ADR-0228](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0228-a-serviced-read-may-revise-the-plan-once-and-the-turn-stops-looking-at-a-bound-or-a-deadline.md) §4's planner-pass limit and [ADR-0194](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0194-a-ceiling-on-what-the-world-may-cost-is-decided-before-the-act-and-an-unknown-price-is-never-zero.md)'s optional spend ceiling.
- **Unchanged and ratified:** query composition and placement, [ADR-0246](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0246-reach-does-not-bind-at-all-on-a-search-bound-to-a-destination-the-user-chose-and-the-supply-type-refuses-no-placement.md) §1–§2; the park, [ADR-0244](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0244-a-confirm-on-a-search-parks-as-a-durable-question-and-the-answer-runs-that-exact-read-once.md); the deadline, [ADR-0241](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0241-the-search-seam-is-handed-the-deadline-it-runs-under-and-an-expiry-is-an-outcome-of-its-own.md) §1; the policy floors, ADR-0021 §5 and ADR-0016 §4; Tier 0, ADR-0199 §3 and ADR-0004.

**Controller direction (owner, 2026-09-27): Direction, not ratified.** The page moved under Authorizing. A search that must ask goes back to planning to ask, the question lives in its story, and the answer is a new activation that approves the lookup shown, spent by that one search; the query composer reads digesting's records, never raw outside content; "turn" is now "activation". Once ratified this would supersede [ADR-0244](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0244-a-confirm-on-a-search-parks-as-a-durable-question-and-the-answer-runs-that-exact-read-once.md)'s parked question (its own durable record, one open per conversation, withdrawal and expiry, and the answer running the exact read once), and the two-searches-per-turn bound resting on ADR-0228 §4. The expiry and unanswerable-question clauses of ADR-0247 §8(b), (c) below describe the parked question and would go with it.

**Left open by the direction:** how searches are counted now that planning runs in rounds (ADR-0247 §13 names expanded planner passes as the condition on which a count is owed again); whether the direction's "outside content decides whether, never what" covers the content of a query to the configured provider, which ADR-0247 §§3–4 accept outside content may steer; and whether an unanswered question expires.

**What the audit records for an automatic search** (ADR-0247 §8(d)): the ruling carries the connection reference the search ran under and the binding carries the origin, so an auditor reads which configuration authorised a call off the decision alone, with no store lookup. No surface shows the reference; the decision listings say the owner configured this provider and quote no identifier. **What a configuration change does** (§8(b), (c)): it ends the authority for every later search and rewrites no recorded decision; a parked question bound to the old origin or connection is refused at the answer, and unconfiguring leaves an open question unanswerable until it expires.

Implementation inspected at [7fbc7eac](https://github.com/leonapivato/ai-assistant/commit/7fbc7eac) on 2026-09-11: the query is one GET to the configured origin carrying the query and a result count (`WebSearchEgress` in `src/ai_assistant/tools/web_search.py`); the gates run in `SearchServicer.service` in `src/ai_assistant/orchestration/reads.py` and `ThresholdActionPolicy.decide` in `src/ai_assistant/permissions/policy.py`. The wiki explains the sources and the rulings; it amends neither.

</details>
