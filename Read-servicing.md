[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) → **Read servicing**

**When may the hub service a planner's read request, and what comes back?**

A read request asks the hub to obtain evidence for planning or answering. Orchestration handles it after a proposal returns. A request can contain several kinds of read, each subject to its own source and authorization rules.

**“Read requested?” checks whether the plan carries a usable read request.** If it does, the hub proceeds to the servicing checks below. If it does not, the current plan goes to the handoff. A proposal can contain both steps and a read request; the request alone grants no permission to read.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJydlE9r20AQxb_KsD70YtXkjxMwJSXETSiGUBznUKwexrtja_BqV90dWQ12vnvRqpbdHnsSEvve_N68RXulvSE1UWvrG11gEFhMcwcA8HWZqzmhgUA_a4ryaRVGd-gM6DoEcgK0Y0NOU65-QJbdwf0-V4s6OKgolCwxCULrECnsWLPbfM7Ve-d-30oOz_4Az2mO9sGAFCinw9BgBEPasiOTzGZEFVQWHbQcZ_M7z-eE8bjM1YN3wq4maFgKkIJ66FbdCzqI7xQP8JAoorc7AoclGYi-DppiHxuryr4BoS6gDfUhgi5Ib2Pv9pDGPy1z9YRSUEiQhkxdWdYoBCGl7BxbMHYJLRYYyIDlkqU3e0pm032uXvp9aF9WloTMaY3TU4LZMldpQY6afjc9ferB16J9SSfkTv6IbOtA4ANUGITRnko4wOvR1wfesEP7t3lfHZ01t-4c-zmzlGa-zNWXHdq6XUaqMdCOI_tTI6_dwdx1r9qy3sIj5KoQqeJkNNqwFPXqo_blyJJ3WPEOxY-QM4yRo6CTUcNbHn2z6By7zaApULIKY6SYic_oF-la0kzI1eKfqwGBSmQXYd0mzdU5xvx_MbJjzIEUlJVYpdFT0mwImoL-XBafni0pcAS01jdkjghR3izBDNZs7WRgVoRrGkYJfkuTweX45opWQ-2tD5PBxe3leHx9LpsfZXqt6baXXdzg1TX2suvx1aVRQ1VSKJGNmuyVFFS2fwdDa6ytqPehwlr8y5vTaiKhpqGqK4NCU8ZNwLL7-P4bcrd4Vw)

```mermaid
flowchart TD
    I["Read request<br/>and current evidence"] --> A{"Turn permits<br/>read servicing?"}
    A -->|No| N["Record that servicing was declined<br/>Keep plan and evidence"]
    N --> F["Continue with the current plan"]
    A -->|Yes| C["Resolve named sources<br/>and apply each read's checks"]
    C --> G["Gather and deduplicate records<br/>within the shared limit"]
    G --> D{"Servicing completed?"}
    D -->|Yes| K["Keep new evidence<br/>and read outcomes"]
    D -->|Failure or partial servicing| U["Keep original evidence<br/>Record the servicing failure"]
    K --> R["Evaluate plan revision"]
    U --> R

    click F "https://github.com/leonapivato/ai-assistant/wiki/Planning#what-passes-to-execution" "The current plan remains final"
    click R "https://github.com/leonapivato/ai-assistant/wiki/Plan-revision#the-map" "Decide whether another pass is allowed"
    style K fill:#dbeafe,stroke:#2563eb,color:#172554
    style R fill:#dcfce7,stroke:#16a34a,color:#14532d
```

The first decision concerns the turn's output audience. The next two boxes group the work done for the requested read kinds; they do not grant blanket access to every source. A refused or unavailable source can contribute no record while other kinds still contribute evidence.

## Which reads may run?

**The turn must permit servicing.** An operation whose output audience is unbounded does not service these requests. Emitting a request does not override that restriction; the hub retains the current plan and existing evidence.

Within a permitted turn, the hub handles the kinds the planner requested:

| Read kind | What the hub resolves or checks |
| --- | --- |
| Stored-record query | Search the owner's records using the proposed query. |
| Citation hop | Resolve labels against records shown to this planner call, then follow their supporting records. |
| Local file | Resolve a label from the shown file listing and fetch under the configured source's restrictions. |
| Structured read | Search records by the supported window and label filters, subject to its servicing conditions. |
| Web search | Compose the search from the turn's own words and require recorded authorization, destination checks, and the conversation's search allowance. |

Reads share a bounded allowance of new records. The hub removes duplicates against evidence already supplied and records admitted earlier in the same servicing. A read that could not run is distinct from one that ran and found nothing.

The web-search servicer does not pause to ask the user for permission. A search without the required recorded authorization does not run. Reading from an external service can disclose information; the request alone authorizes no disclosure.

## What comes back?

**Successful servicing adds evidence and read outcomes.** The records become available for a permitted revision and for the reply. A completed empty structured read also supplies a fact about that specific search, even though it adds no records.

**A refusal is distinct from a servicing failure.** For example, a file fetch may refuse the named entry, adding nothing while other reads continue. A handled failure or partial servicing discards that servicing's new records and preserves the evidence the planner already had. The hub records what occurred.

Servicing does not broaden a failed request, substitute another read, or decide that a new plan is warranted. [Plan revision](https://github.com/leonapivato/ai-assistant/wiki/Plan-revision) makes the next decision from the resulting facts.

## Example

In the [campsite example](https://github.com/leonapivato/ai-assistant/wiki/Planning#example), the proposed query asks which campsite the owner used last summer. A permitted read might return a previous reservation with identifier `PR-07`. That supplies a possible booking argument; it confirms neither current availability nor a new reservation.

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

</details>
