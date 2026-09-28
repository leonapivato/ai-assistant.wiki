[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → [Acting](https://github.com/leonapivato/ai-assistant/wiki/Acting) → **Read servicing**

**When may the hub service a planner's read request, and what comes back?**

A [read request](https://github.com/leonapivato/ai-assistant/wiki/Read-request) carries the reads planning chose. Reads are actions: [authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) checks them and acting runs them. Each plan can carry one request, with **at most one ask of each read kind**. Acting services those kinds one after another, under their source and authorization rules, without calling the planner between them. The definition shows the request's fields and examples; this page follows what happens to it.

A proposal can contain both acts and reads; the request alone grants no permission to read.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eNqlVdtu2zgQ_ZWB8tAXXxrHThZK0UWQIN0im2QRtwiKah9ochQRpkktL3GMOP_eISVZKvat1ZM0mDlz5sxFrxk3ArMcslKZLa-Y9fDlqtBAz-fvRfaATIDF_wI6_2Flpx-ZFsCDtag94LMUqDkW2b8wHn-Ei9ciu-BePjMvjYYa7UZ6l8JsxHFonyWX-unPIntrclzEwP2d2cNdysaNFeAr5ntn2DIHArmSGkUCu0GsoVZMQ2QzYNFg3iUy14R3abSXOiBspa8IFg_UY_QhoCHxDd0e7huLC6sny-oKloRyr7FnkwNx2xjn4fg9aNySOJGzO4DF5z7VkkRDAWuphRuB1ECOaFMJxxP423CmoJQKk2U2gUdcUSJmeZUsJxO4NgTPWunnE7iUvtG2MnWyLSaw9DZwHyzGRrFGodNoplgxbugBcbG7rk-3PdPb2DJtSBrbtbllHHvU63JJFS2TBph01Pjik1tKd1HXagfUa3AmWHLhFfK1S-1RMg7BT_JcJhaf-oZbdEH5Ebi1rEkk-i6DY6rB5jxsgmIeaQhEqJXkzKda_6_7p2aaOm7noE3qtKbqSGy1H5aeWOz_Io4KB7MJJZOK1NzD11izN_U5COk4S4MpXe_5zg0HoJ9M6qCSlLEbzCRD24cW_CfWt-0O5AMS3GxqhZ5Y3BCLBBtzdZCHVUx7ZYInf-y1QC2al5uk9ENSmkZEt0o78K0wlCthfel6ak0gWCpThJ7l1wam0M0nrSJfwzUUWeV97fLp9In2K6wmxGKq0GhWxxtgpkyOmXPSeab9dCvXcvpPm7TIKPox7nlHA4RBlzgU2TDN519JE8_WuJ3nlOoKS6llWp10M15Y1NeBKYE1Ih68h8kffrvG9oA2qm_YerA-h8obzZPg7fnxO4XUPDoOKj8SK2Qljpy3Zo350WxxeoKrETfK2Pzo-Gy2WMyHYQ9dGC85nh3Cjk_ZyZwdwuaLk5kYhi2bMG10n-p0fjb_Y9V-jrdS-Cqf1S-dQTBHPwzLdvkCFoXORpBt6OYzKeiH8ppRoZv0axFYMqo_eyMHFrxZ7jQnO90tJEuoBS30lWR0cTet-e0HlmI2ig)

```mermaid
flowchart TD
    I["Read request<br/>and current evidence"] --> A{"Activation permits<br/>read servicing?"}
    A -->|No| N["Record that servicing was declined<br/>Keep plan and evidence"]
    N --> F["Continue with the current plan"]
    A -->|Yes| O
    subgraph S["One servicing: at most 10 new records"]
        O["Requested kinds, in order<br/>1. Local file<br/>2. Web search<br/>3. Forecast<br/>4. Citation hop<br/>5. Structured read<br/>6. Stored-record query"] --> M
        M{"Another requested kind?"} -->|Yes| C["Service the next kind<br/>Apply its source checks and limits"]
        C --> G["Record result, skip or refusal<br/>Accumulate deduplicated records"]
        G -->|Next kind; no planner call| M
        C -->|Handled servicing failure| U["Stop; discard this servicing's new records<br/>Keep earlier evidence and record failure"]
        M -->|No: servicing complete| K["Keep new evidence<br/>and read outcomes"]
    end
    K --> R["Return results to planning<br/>The next round is due"]
    U --> R

    click F "https://github.com/leonapivato/ai-assistant/wiki/Planning" "What planning does next"
    click I "https://github.com/leonapivato/ai-assistant/wiki/Read-request" "Definition and examples of a read request"
    click R "https://github.com/leonapivato/ai-assistant/wiki/Planning" "Read results make the next planning round due"
    style K fill:#dbeafe,stroke:#2563eb,color:#172554
    style R fill:#dcfce7,stroke:#16a34a,color:#14532d
    style S fill:none,stroke:#64748b,stroke-width:2px,stroke-dasharray:5 5
```

The first decision concerns the activation's output audience. Inside the dotted box, the return arrow advances to the **next kind already in this request**. Unrequested kinds are skipped. A refused or unavailable source may add nothing while the remaining kinds continue; a handled servicing failure takes the separate exit. Only after servicing returns do its results go back to planning.

## Which reads may run?

**The activation must permit servicing.** An operation whose output audience is unbounded does not service these requests. Emitting a request does not override that restriction; the hub retains the current plan and existing evidence.

Within a permitted activation, the hub considers requested kinds in the following order, regardless of their order in the proposal:

| Read kind | What the hub resolves or checks |
| --- | --- |
| Local file | Resolve a label from the shown file listing and fetch under the configured source's restrictions. |
| Web search | Compose the query from what the activation knows and send it to the configured provider under the permission policy's floors and the sending limits; see [Web search authorization](https://github.com/leonapivato/ai-assistant/wiki/Web-search-authorization). |
| Forecast | Request the configured provider's forecast for its configured place and horizon; the ask carries no place or date the planner wrote. |
| Citation hop | Resolve labels against records shown to this planner call, then follow their supporting records. |
| Structured read | Search records by the supported window and label filters, subject to its servicing conditions. |
| Stored-record query | Search the owner's records using the proposed query. |

All kinds share an allowance of **ten new records per servicing**, counted after deduplication against existing evidence and records admitted earlier in this servicing. Earlier kinds can leave less room for later ones; each kind also keeps its own limits. A read that could not run is distinct from one that ran and found nothing.

A web search runs without a question only under recorded authorization. Where the ruling needs the user's answer, authorizing sends processing back to planning to ask; the question lives in its [story](https://github.com/leonapivato/ai-assistant/wiki/Stories), and the user's answer is a new activation. Reading from an external service can disclose information; the request alone authorizes no disclosure. [Web search authorization](https://github.com/leonapivato/ai-assistant/wiki/Web-search-authorization) opens that box.

## What comes back?

**Successful servicing adds evidence and read outcomes, and they return to planning.** Read results make the next planning round due. Structured results return to planning directly; unstructured outside content, such as search results, goes to digesting first, and planning sees only digesting's evidence, which keeps the mark of where it came from. The records join the [supplied evidence](https://github.com/leonapivato/ai-assistant/wiki/Supplied-evidence) for the next round and for the reply. A qualifying empty structured read also supplies an [empty-read fact](https://github.com/leonapivato/ai-assistant/wiki/Empty-read-facts) about that specific ask, even though it adds no records.

**A refusal is distinct from a servicing failure.** For example, a file fetch may refuse the named entry, adding nothing while other reads continue. A handled servicing failure stops the remaining reads and discards this servicing's new records. Evidence from before this servicing, including an earlier servicing's results, remains. The hub records what occurred.

Servicing does not broaden a failed request, substitute another read, or decide that a new plan is warranted. The next [planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) round makes the next decision from the resulting facts.

A later planning round can choose another request, including a new ask of a previously requested kind. That servicing has its own ten-record allowance and deduplicates against all accumulated evidence. Its results return to planning in turn; the controller's limits on processing bound how many rounds run.

## Typed read outcomes

Each ask that is reached gets a typed outcome, so planning is told what happened rather than inferring it from an empty pile of records.

| Outcome | Meaning |
| --- | --- |
| Returned | New records were admitted without the result being classified as truncated. |
| Empty | The source completed the read but found no matching records. |
| Duplicate | The returned material was already held; no new records were admitted. |
| Truncated | A limit prevented a complete result; some records may still have been admitted. |
| Refused | The read was refused under the source's rules. |
| Failed | The source operation failed. |
| Expired | The applicable deadline had passed. |

A source returning a typed failure is different from servicing itself failing partway through, and an ask never reached may have no outcome at all. These outcomes describe the read, not whether the user's requirement holds: “forecast returned” does not mean “the weather is dry”, and “no matching memory” does not mean the event never happened.

## Example

In a variation of the [campsite example](https://github.com/leonapivato/ai-assistant/wiki/Riverside-example), suppose the planner is shown a trip-notes file and requests both that file and a stored-record query for last summer's reservation. The hub handles the file first, skips the three unrequested kinds, then handles the query. The planner is not called between the two reads.

If the file is refused, the query can still return the campsite identifier `PR-07`. If the query instead suffers a handled servicing failure, any new record from the file is discarded too. Successful evidence can inform the next planning round; it confirms neither current availability nor a new reservation.

## Explore deeper

| Page | What you’ll understand |
| --- | --- |
| [Empty read facts](https://github.com/leonapivato/ai-assistant/wiki/Empty-read-facts) | What a qualifying empty structured read tells the next planning round. |

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Read request](https://github.com/leonapivato/ai-assistant/wiki/Read-request) | Definition and examples of the asks that enter this process. |
| [Web search authorization](https://github.com/leonapivato/ai-assistant/wiki/Web-search-authorization) | When a web search runs on its own, when it asks the user first, and what bounds it. |
| [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) | Where read results return, and how the next round uses them. |
| [Plan generation](https://github.com/leonapivato/ai-assistant/wiki/Plan-generation) | How the model names the evidence it needs. |

<details>
<summary>Sources and verification</summary>

Implementation and governing clauses inspected at [4e150836](https://github.com/leonapivato/ai-assistant/commit/4e150836f0a3b95352d36ce98bd41b123aecfef9), on 2026-09-10. This is a source review, not an end-to-end workflow test.

- **Placement and audience:** [ADR-0226](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0226-the-planner-names-one-more-read-beside-its-plan-and-the-loop-services-it-into-the-supply.md) §§3–7, checked against [LearningLoop.respond](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/loop.py) and [service_read_request](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/reads.py). The turn gate uses the operation's declared bounded audience. Source checks occur within servicing.
- **Kinds and limits:** [ADR-0230](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0230-the-planner-names-a-file-it-was-shown-and-the-loop-fetches-it-into-the-supply.md) §§1–7 adds shown-file fetching; [ADR-0231](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0231-the-planner-asks-for-a-search-the-turns-own-words-compose-it-and-the-results-come-back-as-records.md) §§1–6, 9, 11 adds search; [ADR-0240](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0240-the-planner-asks-by-window-and-label-and-an-empty-structured-read-sends-it-back-to-plan.md) §§2–7 adds structured reads and the empty-result exception. Servicing order is file, web search, citation hop, structured read, then stored-record query. The allowance is ten new records per servicing, counted after deduplication.
- **Search amendments:** [ADR-0235](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0235-the-establishing-act-rides-an-answer-to-a-confirmation-live-or-recorded-and-a-refused-search-reaches-the-user-as-history-and-not-as-work.md), [ADR-0238](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0238-a-destination-the-user-chose-may-be-told-what-the-turn-knows-and-the-searching-that-follows-runs-under-a-per-conversation-budget.md), [ADR-0241](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0241-the-search-seam-is-handed-the-deadline-it-runs-under-and-an-expiry-is-an-outcome-of-its-own.md), and [ADR-0242](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0242-the-act-that-trusts-a-destination-has-its-own-surface-and-a-search-that-did-not-happen-is-explained-in-the-reply.md) preserve recorded search authorization and add the applicable trust, conversation-budget, deadline, and reporting rules. Checked against SearchServicer and service_read_request. A refused search is reported under the amended rules; the page does not retain ADR-0231's superseded claim that the reply receives no new information about it.
- **Outcomes:** ServicedRead and ServicedCarriers distinguish new records, refusals, completed empty structured reads, and failures. The failure branch summarizes handled read failures; cancellation and unexpected errors are not successful empty reads. File refusal is not the all-or-nothing failure path. The map groups per-kind checks and does not prescribe a single authorization decision for the whole request.
- **Forecast and typed outcomes:** carried over from the retired Investigating the request page (inspected at [ec0a23d4](https://github.com/leonapivato/ai-assistant/commit/ec0a23d4e46b0578032460441dc09b2a1d0acab9)). [ADR-0260](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0260-a-forecast-read-is-its-own-seam-at-a-configured-provider-and-what-it-mints-carries-the-extent-that-makes-it-evidence.md) §§2–3, 7 adds the forecast kind between the web search and the citation hop. The seven outcomes are [ADR-0251](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/docs/adr/0251-an-attempt-investigates-in-bounded-rounds-over-typed-read-outcomes-and-keeps-a-reserve-to-answer-with.md) §2's, carried per ask by `ReadAskOutcome` ([ADR-0258](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/docs/adr/0258-the-investigations-per-ask-outcome-is-named-read-ask-outcome-and-the-permission-trail-keeps-read-outcome.md)); **Built** at ec0a23d4.
- **Controller direction (owner, 2026-09-27): Direction, not ratified.** Reads are actions authorized in authorizing and run by acting, so the page moved under Acting; results return to planning by readiness (structured results directly, unstructured outside content through digesting); a search that must ask goes back to planning and the question lives in its story; "turn" is now "activation". Once ratified this would supersede ADR-0228's single revision and "no third planning pass" (§§3–4, 7), [ADR-0244](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0244-a-confirm-on-a-search-parks-as-a-durable-question-and-the-answer-runs-that-exact-read-once.md)'s parked question, and ADR-0226's placement of servicing inside planning.
- **Left open by the direction:** the read kinds' own limits and order, the ten-record allowance, the audience gate's place (it may belong to authorizing), which results count as unstructured and go to digesting, and the digesting record's schema; all are kept as ratified or unstated.
- **Two levels of repetition:** [ADR-0226](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0226-the-planner-names-one-more-read-beside-its-plan-and-the-loop-services-it-into-the-supply.md) §1, [ADR-0240](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0240-the-planner-asks-by-window-and-label-and-an-empty-structured-read-sends-it-back-to-plan.md) §5, and [ADR-0228](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0228-a-serviced-read-may-revise-the-plan-once-and-the-turn-stops-looking-at-a-bound-or-a-deadline.md) §§3, 7, checked against [ReadRequest](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/core/types.py), [service_read_request](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/reads.py), and [LearningLoop.respond](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/loop.py). One request admits at most one ask per kind. Servicing handles requested kinds sequentially without a planner call between them. A revision can request a second servicing with a fresh ten-record allowance; no third planning call follows.

</details>
