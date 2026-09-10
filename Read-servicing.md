[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) → **Read servicing**

**When may the hub service a planner's read request, and what comes back?**

A read request asks the hub to obtain evidence for planning or answering. Each plan can carry one request, with **at most one ask of each read kind**. Orchestration services those kinds one after another, under their source and authorization rules, without calling the planner between them.

**“Read requested?” checks whether the plan carries a usable read request.** If it does, the hub proceeds to the servicing checks below. If it does not, the current plan goes to the handoff. A proposal can contain both steps and a read request; the request alone grants no permission to read.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJydVE1v40YM_SvE5NCLPzaJnRTaYosg6W6LbJJFkkVRWD3QM7RFeDSjneHYG8T574VGtuVtb9VJIvjIx_dIvSrtDalCLazf6AqDwPNN6QAA_piV6pHQQKBviaL8Mg_jD-gM6BQCOQFasyGnqVR_w3D4Aa5eS_WcgoOGQs0SMyC0FSKFNWt2y19L9dZVv2oh23u_hfvcR_tgQCqUPhk2GMGQtuzI5GK3RA00Fh20PI76dzXvM42Ps1JdeyfsEsGGpQKp6EC6RR8AHYm_KG7hoYvENF8GbCp4mpXqwVHPpgAUqH0UOH0HjjYQMud4KNY-D3mWLBcZWLEzcQDswAdDIY9wOoLPXqOFBVvKkbMR_ElziIRBVzlyPoJrFhT2Dirf5NhkBE8SkpYUqLUEO0WmbdgHMsOODnxLFF72jtz1zO5eS3XlvFQU9obuGLae9Dpcz0r1lGemrJuj75LTcrurprEvwBIh-hQ0ga5Ir2K2w3Jr-g9yXGcWn3qDA8VkZQBxxQ34lskiRbRdba1TnSwKgSGTGssaJc_6X50_dduz5_YenM_OOgqg0drt8eiZxfZ3dMbS0S7CAtmmQFv42s4svnkPhqPGvIgc-8yf4rHh_SYSBssUDouYZdj5sCv-A-u73c4XRyS0rxtLQlu4nZUql2177Useji7fkU-ifU29FuRM93KblX6cleq3NdrUipjvJNCaI_t-5b92iaXrPrVlvYKPUKpKpInFeLxkqdJ8pH09tuQdNrxG8WPkIcbIUdDJeMMrHn9p9Wa3LBWU6vlfJwaBamQXYcEObamOuz3-327Dfhoo1Q1pNgSbivJS4265G4wROAJa6zdk9q2jvFiC2_bsbHFi5oQLGkQJfkXFydn04pzmA-2tD8XJ6eXZdDo5hj3uYXqh6fIAO73A8wkeYJPp-Zk5hj11MOdd3-picjn5eb77HG7YSFWcNd_3AYOxwhDwpZjCVA1UTaFGNqp4VVJR3f6pDS0wWVFvA4VJ_NOL06qQkGigUmNQ6IZxGbDugm__AOSN99o)

```mermaid
flowchart TD
    I["Read request<br/>and current evidence"] --> A{"Turn permits<br/>read servicing?"}
    A -->|No| N["Record that servicing was declined<br/>Keep plan and evidence"]
    N --> F["Continue with the current plan"]
    A -->|Yes| O
    subgraph S["One servicing: at most 10 new records"]
        O["Requested kinds, in order<br/>1. Local file<br/>2. Web search<br/>3. Citation hop<br/>4. Structured read<br/>5. Stored-record query"] --> M
        M{"Another requested kind?"} -->|Yes| C["Service the next kind<br/>Apply its source checks and limits"]
        C --> G["Record result, skip or refusal<br/>Accumulate deduplicated records"]
        G -->|Next kind; no planner call| M
        C -->|Handled servicing failure| U["Stop; discard this servicing's new records<br/>Keep earlier evidence and record failure"]
        M -->|No: servicing complete| K["Keep new evidence<br/>and read outcomes"]
    end
    K --> R["Evaluate plan revision"]
    U --> R

    click F "https://github.com/leonapivato/ai-assistant/wiki/Planning" "The current plan remains final"
    click R "https://github.com/leonapivato/ai-assistant/wiki/Plan-revision" "Decide whether another pass is allowed"
    style K fill:#dbeafe,stroke:#2563eb,color:#172554
    style R fill:#dcfce7,stroke:#16a34a,color:#14532d
    style S fill:none,stroke:#64748b,stroke-width:2px,stroke-dasharray:5 5
```

The first decision concerns the turn's output audience. Inside the dotted box, the return arrow advances to the **next kind already in this request**. Unrequested kinds are skipped. A refused or unavailable source may add nothing while the remaining kinds continue; a handled servicing failure takes the separate exit. Only after servicing returns does the hub consider a planner revision.

## Which reads may run?

**The turn must permit servicing.** An operation whose output audience is unbounded does not service these requests. Emitting a request does not override that restriction; the hub retains the current plan and existing evidence.

Within a permitted turn, the hub considers requested kinds in the following order, regardless of their order in the proposal:

| Read kind | What the hub resolves or checks |
| --- | --- |
| Local file | Resolve a label from the shown file listing and fetch under the configured source's restrictions. |
| Web search | Compose the search from the turn's own words and require recorded authorization, destination checks, and the conversation's search allowance. |
| Citation hop | Resolve labels against records shown to this planner call, then follow their supporting records. |
| Structured read | Search records by the supported window and label filters, subject to its servicing conditions. |
| Stored-record query | Search the owner's records using the proposed query. |

All kinds share an allowance of **ten new records per servicing**, counted after deduplication against existing evidence and records admitted earlier in this servicing. Earlier kinds can leave less room for later ones; each kind also keeps its own limits. A read that could not run is distinct from one that ran and found nothing.

The web-search servicer does not pause to ask the user for permission. A search without the required recorded authorization does not run. Reading from an external service can disclose information; the request alone authorizes no disclosure.

## What comes back?

**Successful servicing adds evidence and read outcomes.** The records become available for a permitted revision and for the reply. A completed empty structured read also supplies a fact about that specific search, even though it adds no records.

**A refusal is distinct from a servicing failure.** For example, a file fetch may refuse the named entry, adding nothing while other reads continue. A handled servicing failure stops the remaining reads and discards this servicing's new records. Evidence from before this servicing, including an earlier servicing's results, remains. The hub records what occurred.

Servicing does not broaden a failed request, substitute another read, or decide that a new plan is warranted. [Plan revision](https://github.com/leonapivato/ai-assistant/wiki/Plan-revision) makes the next decision from the resulting facts.

A permitted revision can issue another request, including a new ask of a previously requested kind. That second servicing has its own ten-record allowance and deduplicates against all accumulated evidence. Its results can inform the reply, but there is no third planning pass. The outer loop is shown on [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning).

## Example

In a variation of the [campsite example](https://github.com/leonapivato/ai-assistant/wiki/Planning#example), suppose the planner is shown a trip-notes file and requests both that file and a stored-record query for last summer's reservation. The hub handles the file first, skips the three unrequested kinds, then handles the query. The planner is not called between the two reads.

If the file is refused, the query can still return the campsite identifier `PR-07`. If the query instead suffers a handled servicing failure, any new record from the file is discarded too. Successful evidence can support a revision; it confirms neither current availability nor a new reservation.

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Plan generation](https://github.com/leonapivato/ai-assistant/wiki/Plan-generation) | How the model names the evidence it needs. |
| [Plan revision](https://github.com/leonapivato/ai-assistant/wiki/Plan-revision) | Which read outcomes permit another planning pass. |

<details>
<summary>Sources and verification</summary>

Implementation and governing clauses inspected at [4e150836](https://github.com/leonapivato/ai-assistant/commit/4e150836f0a3b95352d36ce98bd41b123aecfef9), on 2026-09-10. This is a source review, not an end-to-end workflow test.

- **Placement and audience:** [ADR-0226](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0226-the-planner-names-one-more-read-beside-its-plan-and-the-loop-services-it-into-the-supply.md) §§3–7, checked against [LearningLoop.respond](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/loop.py) and [service_read_request](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/reads.py). The turn gate uses the operation's declared bounded audience. Source checks occur within servicing.
- **Kinds and limits:** [ADR-0230](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0230-the-planner-names-a-file-it-was-shown-and-the-loop-fetches-it-into-the-supply.md) §§1–7 adds shown-file fetching; [ADR-0231](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0231-the-planner-asks-for-a-search-the-turns-own-words-compose-it-and-the-results-come-back-as-records.md) §§1–6, 9, 11 adds search; [ADR-0240](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0240-the-planner-asks-by-window-and-label-and-an-empty-structured-read-sends-it-back-to-plan.md) §§2–7 adds structured reads and the empty-result exception. Servicing order is file, web search, citation hop, structured read, then stored-record query. The allowance is ten new records per servicing, counted after deduplication.
- **Search amendments:** [ADR-0235](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0235-the-establishing-act-rides-an-answer-to-a-confirmation-live-or-recorded-and-a-refused-search-reaches-the-user-as-history-and-not-as-work.md), [ADR-0238](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0238-a-destination-the-user-chose-may-be-told-what-the-turn-knows-and-the-searching-that-follows-runs-under-a-per-conversation-budget.md), [ADR-0241](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0241-the-search-seam-is-handed-the-deadline-it-runs-under-and-an-expiry-is-an-outcome-of-its-own.md), and [ADR-0242](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0242-the-act-that-trusts-a-destination-has-its-own-surface-and-a-search-that-did-not-happen-is-explained-in-the-reply.md) preserve recorded search authorization and add the applicable trust, conversation-budget, deadline, and reporting rules. Checked against SearchServicer and service_read_request. A refused search is reported under the amended rules; the page does not retain ADR-0231's superseded claim that the reply receives no new information about it.
- **Outcomes:** ServicedRead and ServicedCarriers distinguish new records, refusals, completed empty structured reads, and failures. The failure branch summarizes handled read failures; cancellation and unexpected errors are not successful empty reads. File refusal is not the all-or-nothing failure path. The map groups per-kind checks and does not prescribe a single authorization decision for the whole request.
- **Two levels of repetition:** [ADR-0226](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0226-the-planner-names-one-more-read-beside-its-plan-and-the-loop-services-it-into-the-supply.md) §1, [ADR-0240](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0240-the-planner-asks-by-window-and-label-and-an-empty-structured-read-sends-it-back-to-plan.md) §5, and [ADR-0228](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0228-a-serviced-read-may-revise-the-plan-once-and-the-turn-stops-looking-at-a-bound-or-a-deadline.md) §§3, 7, checked against [ReadRequest](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/core/types.py), [service_read_request](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/reads.py), and [LearningLoop.respond](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/loop.py). One request admits at most one ask per kind. Servicing handles requested kinds sequentially without a planner call between them. A revision can request a second servicing with a fresh ten-record allowance; no third planning call follows.

</details>
