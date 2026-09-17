[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Request lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle) → [Task lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Task-lifecycle) → **Investigating the request**

**How does the current implementation gather information, reconsider its plan and decide when to stop looking?**

This page documents the current Phase 2 implementation at the revision in Sources and verification. It is the baseline for reviewing investigation alongside the [proposed activation-based Phase 1](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation-proposed-design), not an implementation of that proposal.

Investigation currently lives inside a **planner-and-read loop**. The planner receives an already selected goal and the available context. It proposes a plan, optionally asks for information, and can reconsider both its understanding and its plan after those reads. Code services the reads and limits further rounds. There is no separate investigator that first produces a complete feasibility report for an otherwise uninvolved planner.

## The map

```mermaid
flowchart TD
    A["Selected goal and current understanding<br/>Message, context and retained evidence"] --> B["Planner proposes a plan<br/>and optional understanding changes"]
    B --> C{"Information requested?"}
    C -->|No| H["Keep the latest plan and understanding<br/>Carry findings and stopping information onward"]
    C -->|Yes| D{"Read servicing allowed<br/>for this audience?"}
    D -->|No| H
    D -->|Yes| E["Service the requested read kinds<br/>Apply each source's access rules"]
    E --> F["Append admitted records and typed outcomes<br/>Prepare durable evidence records"]
    F --> G{"Another planner round allowed?<br/>Phase, completion, effort and progress checks"}
    G -->|Yes| B
    G -->|No| H
```

This follows the ordinary conversational path. A **round** is one planner call and the servicing of any information request it returns. Multiple read kinds in one request are serviced in sequence, without another planner call between them.

The six phases are responsibilities, not six separate model calls. Here, understanding, investigation and plan formation overlap: the first planner call already proposes a plan, later calls can revise understanding, and leaving investigation retains the latest plan rather than invoking a compulsory, separate Phase 3 model call. A material clarification raised by the final proposal prevents that turn's action execution; it does not necessarily prevent earlier investigative reads.

## What information does the planner start with?

The engine has already selected or opened a goal through [Understanding the request](https://github.com/leonapivato/ai-assistant/wiki/Understanding-the-request). The loop assembles current context, recent conversation, relevant memory retrieved using the goal statement, an episodic supplement, shown-file labels and summaries of that goal's retained evidence. The latest message is also supplied separately.

Within a turn, the initial context and file listing stay fixed. New read results are appended to the supplied records, with duplicates removed. Each later call sees the accumulated read outcomes and the latest recorded understanding of the goal. Available action capability names are refreshed before each planner call.

Retained evidence summaries are a snapshot taken at the turn's start. New evidence rows are prepared during investigation and persisted by the engine afterward; subsequent rounds learn about this turn's reads through the appended records and read outcomes, not through freshly reloaded evidence summaries.

## How does it choose what to investigate?

The **model** decides whether it needs information and which supported read kinds to request. The **code** validates and services those requests. It does not independently invent a research question, widen a query or choose an alternative source when a read fails. An admitted later planner call can make that next choice.

Each plan can carry one information request, with at most one ask of each supported kind:

| Read kind | What it can request today |
| --- | --- |
| Local file | One file identified by a label in the supplied listing; not arbitrary filesystem exploration. |
| Web search | One search through the configured search mechanism. Its query is composed from the latest user message, not from the planner's research query or retrieved private context. It does not automatically open result pages. |
| Forecast | A forecast from the configured provider for its configured place and horizon; not an arbitrary place/date query authored by the planner. |
| Citation hop | Follow the stored evidence references of one or two labelled memory records. |
| Structured memory read | Select stored episodes using supported time, people and topic filters, optionally with a relevance query. This is not a live calendar or email API read. |
| Relevance memory query | Search the owner's memory store using a query composed by the planner. |

That table also gives the servicing order. Each servicing shares an allowance of ten newly admitted records across its kinds. Individual sources retain their own restrictions, permission checks and outcome reporting. A read request does not grant permission to disclose information or contact a destination. Unbounded-audience channels do not service this investigation request.

There is no dedicated “read another goal's detailed record” kind in this interface. The selected goal is an input, and relevant discussion may be retrieved from memory; those are not a general on-demand goal-record lookup. Likewise, an advertised action capability and an investigative read kind are different interfaces.

## What happens when a read returns nothing useful?

The next planner call receives a typed outcome, rather than having to infer what happened from an empty pile of records.

| Outcome | Meaning |
| --- | --- |
| Returned records | New records were admitted without the result being classified as truncated. |
| Empty | The source completed the read but found no matching records. |
| Duplicate | The returned material was already held; no new records were admitted. |
| Truncated | A limit prevented a complete result; some records may still have been admitted. |
| Refused | The read was refused under the source's rules. |
| Failed | The source operation failed. |
| Expired | The applicable deadline had passed. |

A source returning a typed failure is different from the orchestration servicing itself failing partway through. A completed servicing can pass its failure outcome to another planner round. An incomplete servicing does not qualify for that continuation. An ask never reached may have no outcome entry at all.

These outcomes describe the read, not whether the user's requirement holds. “Forecast returned” does not mean “weather is dry.” “No matching memory” does not mean the real-world event never happened.

## When does it keep looking, and when does it stop?

The planner can stop asking whenever it judges the supplied context sufficient. Code does not independently prove semantic completeness at that point. If another read was requested and serviced, code applies mechanical admission checks before another planner call.

For a conversational attempt, the current declarations are:

- Four planner calls as the attempt's threshold for admitting additional rounds. Every new user turn still gets its first planner call, even when that threshold has been spent; this is not a lifetime four-call cap on talking about a goal.
- A three-minute accumulated working allowance, with thirty seconds held back from the investigation admission threshold. Waiting between user turns is not working time.
- A twenty-second per-turn planning budget for the text and streaming conversational operations.
- Stop after two consecutive servicings in the turn admit no new records. A servicing that admits a record resets that count.
- Additional rounds require the attempt to be in Investigate. Spoken attempts have no declared iteration allowance; the spoken operation also has no additional-round planning budget.

The time checks govern **starting another call**, not cancelling a call already running, so they are not hard end-to-end response deadlines. The reserve leaves room for later work but does not guarantee its duration. Replanning does not reset the attempt's consumed effort.

“Progress” here is deliberately narrow: new admitted records, not a model judgment that the research is getting closer to answering the question. A useful negative result can count as unproductive, while a new but irrelevant record can count as productive.

The last plan's read request is still serviced before the next-call check, subject to the read's own rules. Consequently, the final findings can inform the reply even when no planner call remains to incorporate them into a revised plan. Stopping at an effort bound is not proof of feasibility, infeasibility or goal completion. The composing stage receives a stopped-while-asking indication for the applicable bounds so it can explain the remaining uncertainty.

## What survives the turn?

The engine retains the goal's interpretation revisions, plans, attempt effort and evidence records. An evidence record describes a read's outcome, supported scope, source identity where supplied, times and references to retained records where available. It is **not a saved copy of the entire research context or every source response**. Search and fetched-file result content is not made durable merely by recording an evidence row.

A later turn rebuilds its conversation and memory supply; it does not restore the exact previous prompt. It also receives the selected goal's retained evidence summaries. Therefore, saving an evidence record and retaining all the information needed to answer a later question are different guarantees.

Evidence scope comes from what the returned records actually declare, not from what the query hoped to find. A search result without structured scope does not acquire a place or date just because the search asked about one.

An eligible newer, answering read can mark an older row **superseded** when it has matching source/basis and covers the older row's support. The older row stays in history. A failed refresh does not erase an earlier successful reading, and a Saturday-only refresh cannot retire evidence covering a whole week.

## What does this establish for later action?

Investigation supplies material for planning and answering; it does not itself authorize an action or prove that every prerequisite is satisfied. The evidence contract distinguishes coverage, the required kind of evidence or interpreted proposition, standing, and recency. A successful read alone must not substitute for an interpretation such as “the forecast meets the user's dry-weather condition.”

Freshness is relative to the consuming step's declared recency requirement, not a universal expiry on evidence. A step declaring no recency requirement imposes none. Retained historical information can still be useful to explain what was known even when it is too old for a particular action.

The inspected implementation contains the four-test evidence predicate and uses it when considering reuse of a completed effect. This page does **not** establish that the complete later-phase conditional-dispatch design is implemented; that requires its own Phase 3–5 review.

Two specific boundaries also matter to this review:

- **Changed understanding:** storage can atomically mark named evidence rows inapplicable, but the engine's interpretation-write path currently supplies no invalidation set. Automatic marking when requirements change must not be claimed from the storage capability alone.
- **Investigation after execution:** ADR-0255 specifies a guarded return to investigative work after certain unexpected findings. The inspected loop still rejects additional rounds once the attempt has passed Investigate; this review found no implementation of that licence in the engine/loop path.

## A concrete example

Consider asking where an agent's office is, with a relevant memory that cites its supporting record. A controlled implementation test follows this sequence:

1. The first planner call requests the evidence behind the supplied memory.
2. The result identifies the agent and cites another record; the next call requests that record.
3. That result supplies an office location and cites a further record; the third call follows it.
4. The final record says the office moved. The fourth planner call receives all the discovered material and asks for no further read.

Each next reference only becomes available after the preceding read. This demonstrates a multi-round information path, not a model-quality guarantee: the test uses scripted planner choices.

For the campsite scenario, the same mechanism can request relevant memory and the configured forecast. A complete availability, pricing and booking walkthrough additionally needs suitable integrations and later-phase behavior. The presence of an investigation loop does not by itself establish those capabilities.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Understanding the request](https://github.com/leonapivato/ai-assistant/wiki/Understanding-the-request) | Current goal association and interpretation before and during this loop. |
| [Understanding an activation — proposed design](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation-proposed-design) | The activation-based handoff under discussion, including proactive inputs. |
| [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) | The broader planner map; its older two-call investigation description is superseded by this page's inspected baseline. |

<details>
<summary>Sources and verification</summary>

Inspected on 2026-09-17 at application revision [ec0a23d4](https://github.com/leonapivato/ai-assistant/commit/ec0a23d4e46b0578032460441dc09b2a1d0acab9). This is current-implementation documentation requested for the owner's phase-by-phase review, not a claim that all of [#2255](https://github.com/leonapivato/ai-assistant/issues/2255) has passed acceptance. No application code or ADR is changed by this page.

- [LearningLoop](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/orchestration/loop.py): allowance declarations, `_stop_reason`, `_turn` and `_planned` establish the map, supplies, iteration and stopping behavior.
- [Read servicing](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/orchestration/reads.py) and [read types](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/core/types.py#L8942) establish the six kinds, servicing order, ten-record allowance and typed outcomes.
- [Evidence composition and refresh](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/orchestration/evidence.py), [engine persistence](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/orchestration/engine.py#L9548), [interpretation writes](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/orchestration/engine.py#L10480), and [effect reuse predicates](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/orchestration/effects.py) distinguish implemented producers and consumers from storage/schema support alone.
- [ADR-0251](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/docs/adr/0251-an-attempt-investigates-in-bounded-rounds-over-typed-read-outcomes-and-keeps-a-reserve-to-answer-with.md) §§1–7 and 12–13 govern rounds, effort, reserve and progress; [ADR-0258](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/docs/adr/0258-the-investigations-per-ask-outcome-is-named-read-ask-outcome-and-the-permission-trail-keeps-read-outcome.md) names the per-ask carrier `ReadAskOutcome`.
- [ADR-0252](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/docs/adr/0252-evidence-is-what-a-response-supports-sufficiency-to-act-is-four-mechanical-tests-and-a-refresh-supersedes-the-row-it-displaces.md), read with [ADR-0253](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/docs/adr/0253-the-plan-declares-what-a-step-waits-on-what-fills-its-arguments-and-what-must-be-evidenced-before-it-is-dispatched.md), defines evidence, condition declarations, refresh and invalidation. The engine omission described above is not an amendment to their invalidation requirement.
- [ADR-0260](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/docs/adr/0260-a-forecast-read-is-its-own-seam-at-a-configured-provider-and-what-it-mints-carries-the-extent-that-makes-it-evidence.md) adds the configured forecast read and its evidence scope. Search/query disclosure remains governed by its own contracts, not by the planner's desire for another read.
- [ADR-0255 §10](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/docs/adr/0255-the-driver-walks-a-plan-in-dependency-order-claims-each-step-under-its-attempt-and-stops-rather-than-acting-under-an-unfinished-one.md) specifies re-investigation after certain completed execution walks. Its licence must not be inferred from the ordinary loop: `_stop_reason` still checks `phase is INVESTIGATE`, and the engine/loop expose no such licence path at this revision.
- [Investigation tests](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/tests/orchestration/test_loop_investigation.py), [read-outcome tests](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/tests/orchestration/test_read_outcomes.py), and [evidence tests](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/tests/orchestration/test_goal_evidence.py) supply controlled cases. Their scripted choices do not evaluate a live model's research quality.

The older Planning, Read servicing and Plan revision pages retain earlier inspected revisions. This page is the current Phase 2 baseline; those pages' two-call limits must not be read as the current loop's behavior.

Verification for this review: the investigation, read-outcome and goal-evidence test modules passed **139 tests**. A broader run including engine persistence tests was interrupted after it stopped producing progress; no complete passing result is claimed for that broader run. These checks are not a full lifecycle acceptance test or a comparative evaluation of the proposed design. Markdown, local link targets and diagram source were checked; no visual Mermaid rendering was available.

</details>
