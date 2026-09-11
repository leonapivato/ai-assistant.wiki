[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) → [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) → **Web search authorization**

**When does a web search run on its own, when does it ask the owner first, and what bounds it?**

A web search sends one query string to the search provider the owner configured, and nothing else leaves the machine. [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) shows where the search sits among the other read kinds; this page opens that one box. The hub answers three questions in order: **may this provider be told what the assistant knows**, **may this query be sent without asking**, and **what bounds the sending**. Each question is one gate, and each gate has its own page below.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eNqtVMFu2zAM_RXBvWxAsrRJ12zZ0CJYkUuBLm0KrEO9gyLRsWBZ9CS5ntH230fJiZMedimWU0zp8fGRj3pKBEpIZizJNDYi59azu8vUMPrdPKTJUnNjwDLuCscypD-sgTVzwK3I0-QXGw7P2fIpTVYxwiqLj0qC_bq2o3OBJlOb2oK8SJOXLukyIJ6v8ZndU_pr9JTLPioB8kvE-ByYhUq3zPHWsSZvieUQ-hPcM7si7DcsK3TAAuJ3DbZlmcUyJmly7mPc19awwmDjuuwOhAXvmIFHEgXGg-3TX0UtC9KyRK0EpdOI1jGhSdpFhFeWCmUShOYkahBjVrmCNcrnyhClBZejlq7Xu9gXvXoIbTKS1YY6FOuTwKVWBmImTkch6KpwSYCik01f3qJv3DzMhdsiXoY_XPhOf5fE0Yjo03mFJkbeoQGGlJNVxEozIemOh-P3ffJ5TP69iaM2rqEbrI01__vcYNeAoF1a3rgBI38oTyVVygbwfQdexcbeUtW34GpN7V-DwDLMWaCVrpuM52UFMnYyCFO291JfpfOtBkqXKa1nR1JkAqYD5y0WMDs6OeOTUz4QqNHS1-nHyVgewuZbWAbZROxh8vN0eny2g00_TT4eZ4ew-x4GYxjvYWJ8Nt7DshN5smUT5J2CzJQmufeVm41GG5JUrz-Q5JEGNLxSj9zjiKshd06RcONHjSrU6CZMcSiir1UYUJpQmh_BzHxr8ZK31D22rpX20e9pcki7eAttt7rDNZIvXaS8I2Nt3e8Du-CG2kF9CO_Aa8b5WxiDe0EOiaGoq55x51oWFkGRTbD2wSfuNePq_2i83K7e4PW-DciVrkJDD8vu8iH57ZvI66rSigRD8LMRsJ0r2LAD3UpskHq724jAmQxYUoItuZL0PD8ltBNlfKglZJwgyQtd4LXHVWsExb2tSUtSV5J7uFR8Y3m5Db_8BY6WA_s)

```mermaid
flowchart TD
    Q["Planner asks for a web search"] --> P{"Search provider<br/>configured?"}
    P -->|No| X["Not serviced;<br/>the reply says why"]
    P -->|Yes| K["Compose the query from<br/>what the turn knows;<br/>secrets never enter"]
    K --> F{"Policy floors clear?<br/>price declared,<br/>risk within thresholds"}
    F -->|Yes| S["Send under the deadline<br/>and the spend ceiling"]
    F -->|No| A["Park the exact query<br/>as a question<br/>(one open per conversation)"]
    A -->|Owner answers yes| S
    A -->|Owner answers no,<br/>withdraws, or it expires| X
    S --> R["Results become records<br/>stamped with their provider"]
    style S fill:#dcfce7,stroke:#16a34a,color:#14532d
    style A fill:#fef3c7,stroke:#d97706,color:#78350f
    style X fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    click K "https://github.com/leonapivato/ai-assistant/wiki/Query-composition" "What a query may be built from"
    click F "https://github.com/leonapivato/ai-assistant/wiki/Search-bounds" "The floors that can still ask"
    click A "https://github.com/leonapivato/ai-assistant/wiki/Parked-lookup" "The question and its outcomes"
    click S "https://github.com/leonapivato/ai-assistant/wiki/Search-bounds" "Deadline, spend ceiling, response bounds"
    click R "https://github.com/leonapivato/ai-assistant/wiki/Supplied-evidence" "Where results go as records"
```

Every diamond is checked at the moment the request is built. Yellow is the one place the owner is asked, and asking never blocks the turn: the reply arrives, says a lookup is waiting, and the question stays open until answered, withdrawn, or expired. Green is the only path on which anything leaves the machine, and what leaves is the query string.

## How it works

**The configured provider is the only destination a search has.** Setting up the search provider, its origin, its connection and its credential, is the owner's act of choosing it: from then on it is an audience the owner accepts for what the assistant knows, and a party the assistant may call without asking each time. Removing the configuration revokes both. With no provider configured there is no search to authorize; the reply says the lookup is unavailable. Nothing else is chosen by configuration: a site a search returns is not a destination at all until fetching exists, and the general choosing act is kept for that case.

**The query is composed from what the turn knows.** The model may draw on the owner's notes, earlier turns of the conversation and the records retrieval selected, because the owner has accepted the provider as an audience for them. Placement, which names the people a record may reach, does not narrow a query; only the owner's secrets are always withheld. [Query composition](https://github.com/leonapivato/ai-assistant/wiki/Query-composition) explains what enters and what never does.

**Outside content does not make a search to the configured provider ask.** Every outbound call records whether it was planned over content fetched from outside: a page, a result an earlier search returned. Elsewhere in the system that fact means no standing permission covers the call and the owner is asked. For a search to the configured provider it does not, because the query goes only to a provider the owner chose, and the only harm outside content can do there is to shape a query string the provider was going to see anyway. The same holds for the companion check that a query was composed over stored records at all. Outside content still cannot change the destination. The lineage rule keeps its full force for every other outbound call, an email today and a fetched page later. [Outside-content lineage](https://github.com/leonapivato/ai-assistant/wiki/Outside-content-lineage) states the rule and where it binds.

**The permission policy rules every search and records the ruling.** With the provider chosen and lineage not binding, what can still make a search ask are the policy's own floors: a provider whose per-call price the deployment never declared, or an operator who raised the risk threshold above what a search declares. A search that clears them is ruled allow, recorded, and sent. [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) explains rulings in general; [Search bounds](https://github.com/leonapivato/ai-assistant/wiki/Search-bounds) lists the floors and limits that apply to a search.

**A search that must ask is parked as a question.** The exact query, byte for byte, the provider, and the sentence that saying yes sends this one lookup. The turn answers without it. A conversation holds one open question at a time; it can be answered or withdrawn from the terminal or the browser, and it expires on its own. Answering yes runs that exact read once. [Parked lookup](https://github.com/leonapivato/ai-assistant/wiki/Parked-lookup) defines the question and its outcomes.

**Sending is bounded, not counted.** The provider must answer within the deadline, the call must fit the spend ceiling where the owner set one, and the response is capped in size. A turn can start at most two searches, because a search starts only from a planner pass and a turn has at most two; every turn starts from the owner's message. There is no per-conversation count of searches. [Search bounds](https://github.com/leonapivato/ai-assistant/wiki/Search-bounds) lists them.

**Results become records, stamped with their provider.** They join the evidence for the reply and for later turns, and they carry where they came from, so a later reader can see that a fact arrived from outside.

## Example

Leonardo configured his search provider when he set up the hub. He asks about a bike route he mentioned last week and wants his preferences taken into account. The planner asks for a search; the provider is configured, so the query is composed over his note about the route and his stored preference for gravel: *gravel route Leonberg ferry times*. No floor fires. The search runs, the results become records, and the reply cites them.

Two turns later he asks for more. The next query is planned over the results the first one returned. That is outside content, and it does not matter here: the query goes to the same provider, so it runs without a question, and the reply follows.

If Leonardo's deployment had never declared the provider's per-call price, the same search would be parked instead: *"Search 'gravel route Leonberg ferry times' at your search provider? Saying yes sends this one lookup."* He answers yes from the terminal or the browser, or ignores it and it expires.

Across the hall, his roommate uses the same house assistant. The roommate's question is answered from the roommate's own conversation; Leonardo's note about the route is placed for Leonardo and is not part of anyone else's turn.

## What this page does not cover

Fetching a page a search returned. No such read exists yet, and when it does, a fetched site is a destination nobody configured: the general choosing act, the lineage rule and a bound on chained fetches all apply there as ratified. None of the loosenings on this page carry over to it.

## Explore deeper

| Page | What you'll understand |
| --- | --- |
| [Query composition](https://github.com/leonapivato/ai-assistant/wiki/Query-composition) | What a query may be built from, and what is always kept out. |
| [Outside-content lineage](https://github.com/leonapivato/ai-assistant/wiki/Outside-content-lineage) | What "planned over outside content" records, and where it makes a call ask. |
| [Parked lookup](https://github.com/leonapivato/ai-assistant/wiki/Parked-lookup) | The question a search that must ask becomes, and its outcomes. |
| [Search bounds](https://github.com/leonapivato/ai-assistant/wiki/Search-bounds) | The floors and limits on sending a search. |

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) | How a ruling is recorded and answered for actions in general. |
| [Confirmation](https://github.com/leonapivato/ai-assistant/wiki/Confirmation) | What the owner is shown before answering. |
| [Supplied evidence](https://github.com/leonapivato/ai-assistant/wiki/Supplied-evidence) | Where search results go once they are records. |

<details>
<summary>Sources and verification</summary>

This page describes the intended design after the owner's security-pass rulings of 2026-09-11, recorded on [#2248](https://github.com/leonapivato/ai-assistant/issues/2248) and not yet ratified as ADRs. Where the ratified corpus differs, the difference is stated here rather than hidden:

- **Chosen by configuration.** [ADR-0238](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0238-a-destination-the-user-chose-may-be-told-what-the-turn-knows-and-the-searching-that-follows-runs-under-a-per-conversation-budget.md) §1 rules today that only a recorded user act chooses a destination and configuration never does; [ADR-0193](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0193-a-standing-recipient-grant-is-a-user-act-on-a-canonical-destination-set-and-never-covers-a-call-planned-over-external-content.md) §3 requires a separate standing grant. The ruling folds both into configuration for the search provider only.
- **Lineage on a search to the configured provider.** [ADR-0181](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0181-an-egress-call-records-whether-it-was-planned-over-external-content.md) §5 and ADR-0238 §5 (the four closed-loop conditions) and §8 (the one-way clean flag) bind today; the ruling retires them for search and keeps them for every other destination. [#2212](https://github.com/leonapivato/ai-assistant/issues/2212) is decided by this.
- **No per-conversation search count.** ADR-0238 §8's `search_calls_per_conversation` exists today with a default of eight; the ruling removes it in favour of [ADR-0228](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0228-a-serviced-read-may-revise-the-plan-once-and-the-turn-stops-looking-at-a-bound-or-a-deadline.md) §4's planner-pass limit and [ADR-0194](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0194-a-ceiling-on-what-the-world-may-cost-is-decided-before-the-act-and-an-unknown-price-is-never-zero.md)'s optional spend ceiling.
- **Unchanged and ratified:** query composition and placement, [ADR-0246](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0246-reach-does-not-bind-at-all-on-a-search-bound-to-a-destination-the-user-chose-and-the-supply-type-refuses-no-placement.md) §1–§2; the park, [ADR-0244](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0244-a-confirm-on-a-search-parks-as-a-durable-question-and-the-answer-runs-that-exact-read-once.md); the deadline, [ADR-0241](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0241-the-search-seam-is-handed-the-deadline-it-runs-under-and-an-expiry-is-an-outcome-of-its-own.md) §1; the policy floors, ADR-0021 §5 and ADR-0016 §4; Tier 0, ADR-0199 §3 and ADR-0004.

Implementation inspected at [7fbc7eac](https://github.com/leonapivato/ai-assistant/commit/7fbc7eac) on 2026-09-11: the query is one GET to the configured origin carrying the query and a result count (`WebSearchEgress` in `src/ai_assistant/tools/web_search.py`); the gates run in `SearchServicer.service` in `src/ai_assistant/orchestration/reads.py` and `ThresholdActionPolicy.decide` in `src/ai_assistant/permissions/policy.py`. The wiki explains the sources and the rulings; it amends neither.

</details>
