[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) → [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) → **Read request**

**What is a read request, and what can it ask for?**

A **read request** records evidence the planner wants the hub to obtain for planning or answering. An [action plan](https://github.com/leonapivato/ai-assistant/wiki/Action-plan) can carry one request containing at most one ask of each supported read kind. The request describes wanted evidence; orchestration decides whether and how to service it.

## Example

Suppose the planner has been shown a file labelled `F2` containing trip notes, but still needs to identify last summer's campsite. Its model response could include:

```json
{
  "read_request": {
    "file": "F2",
    "query": "Which campsite did we use last summer?"
  }
}
```

This is an illustrative excerpt from a model response, with the rest of the proposal omitted. It contains **two asks in one request**: fetch the shown file and search the owner's stored records. It proposes no web query. The hub services the file before the stored-record query, with no planner call between them.

The adapter converts those fields into typed asks on the plan. With unused optional fields omitted, the corresponding request looks like:

```json
{
  "asks": [
    {"kind": "local_file", "entry": "F2"},
    {"kind": "sighted_query", "query": "Which campsite did we use last summer?"}
  ]
}
```

`ReadRequest` is the system's name for this object; `ReadAsk` is one member of its `asks` collection. The order in the collection does not set the servicing order.

## Supported asks

The model uses the following fields inside `read_request`. These are the supported meanings, not interchangeable ways to search everywhere.

| Model field | Read kind | What it asks for |
| --- | --- | --- |
| `file` | Local file | One label from the [shown files](https://github.com/leonapivato/ai-assistant/wiki/Shown-files), such as `F2`. A label is not a freely chosen filesystem path. |
| `web_search: true` | Web search | A web search whose query is composed separately from the turn's own words. The planner supplies the request flag, not the outgoing query. |
| `labels` | Citation hop | Up to two record labels shown in this planning call, such as `["M3"]`, to reach those records and their supporting evidence. These are not arbitrary stored-record identifiers. |
| `structured` | Structured read | Past conversation records selected by supported time-window and label filters, optionally with its own query. The window concerns when the conversation was recorded. It can request records without a query. |
| `query` | Stored-record query | A relevance search over the owner's stored records using the planner's words. The internal kind is `sighted_query`. |

These rows follow the hub's servicing order. A structured read's label filters concern record metadata; they are distinct from the displayed `M3`-style labels used for a citation hop. [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) explains checks, shared limits, and outcomes.

## How to interpret it

**An ask is separate from an action step.** It does not name a tool capability or pass through action-step selection. Source access, disclosure, and search authorization still apply where relevant. A request neither grants permission nor proves that a read ran.

**No request is an ordinary result.** `read_request: null` on the plan means no evidence was requested. A request object must contain at least one ask. A malformed optional ask can be dropped during conversion while other usable asks survive; this does not automatically invalidate the action proposal.

**A request is not a dependency condition.** A plan can propose a booking while requesting its missing campsite identifier. If the read is refused or no revision is allowed, the incomplete proposal can remain final. Execution must still check its arguments.

**Request, evidence, and outcome are different objects.** The request says what was wanted. Returned records join the [supplied evidence](https://github.com/leonapivato/ai-assistant/wiki/Supplied-evidence) with their provenance. Read outcomes distinguish what happened, including refusals and completed empty reads. A qualifying [empty-read fact](https://github.com/leonapivato/ai-assistant/wiki/Empty-read-facts) can inform a revision without adding a record.

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Action plan](https://github.com/leonapivato/ai-assistant/wiki/Action-plan) | Where the request sits beside proposed work. |
| [Plan generation](https://github.com/leonapivato/ai-assistant/wiki/Plan-generation) | How model response fields become a plan and typed asks. |
| [Plan revision](https://github.com/leonapivato/ai-assistant/wiki/Plan-revision) | Which evidence and read outcomes permit another planning pass. |

<details>
<summary>Sources and verification</summary>

Design and implementation inspected at [4e150836](https://github.com/leonapivato/ai-assistant/commit/4e150836f0a3b95352d36ce98bd41b123aecfef9), on 2026-09-10. Source review; both JSON excerpts are illustrative.

- [ADR-0226](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0226-the-planner-names-one-more-read-beside-its-plan-and-the-loop-services-it-into-the-supply.md) §§1–6 defines the request, asks, conversion, and servicing. Additions are [ADR-0230](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0230-the-planner-names-a-file-it-was-shown-and-the-loop-fetches-it-into-the-supply.md) for files, [ADR-0231](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0231-the-planner-asks-for-a-search-the-turns-own-words-compose-it-and-the-results-come-back-as-records.md) for web search, and [ADR-0240](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0240-the-planner-asks-by-window-and-label-and-an-empty-structured-read-sends-it-back-to-plan.md) for structured reads and empty-result revision.
- [ADR-0229](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0229-a-citation-hop-reaches-the-record-its-label-names-as-well-as-that-records-evidence.md) expands a citation hop to the labelled record itself as well as its evidence. The search authorization and reporting amendments are retained on the parent Read servicing page.
- Checked against [ReadKind, ReadAsk, and ReadRequest](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/core/types.py), [planner prompts and optional-read conversion](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/planning/planner.py), and [read servicing](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/reads.py). The typed-request example omits default fields; it does not replace the model-response grammar.

</details>
