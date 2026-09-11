[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) → [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) → **Web search authorization**

**When does a web search run automatically, when does it ask, and what can stop it?**

This page explains the current implementation of web-search authorization. [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) shows where search fits among the other reads. Three different controls matter: **destination trust** determines the information available to compose a query; **permission policy** decides whether that particular request may run; and **configuration** bounds attempts, time and spending. Choosing a provider and granting it standing permission are separate acts.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJxtVF1P2zAU_StX4WEvQYOWj62bQGV9Q0IdLZSJ7sG1bxqriZ3ZDiGi_Pdd2zSJpvWhbWyfc8-59zhvCdcCk0mSFbrhOTMOlrO1Avr8fF4n84IphQaY3VnINP0Bi8zwfJ38huPjK7h5Wyc_tHpBY5mTWgEriIgpjt835vMVE6V0FhitO4dl5a7XyXukv_H4_Z3ewxMVutMfxPSjHLEPD_1COwFboRKgFR6o9rCk4jO0TqpYm-ea0KHwpgWXI-iG1Pc1l13Nh2evu6wIAJnRJZ2WFlxt1CcbCGpLthtthKWaRdspWh4U7eH2X44eE82TXizkVm4KBIPcb3Q8D6F9j0RxU8tCgD-8kfTlZRv8U5Ov7vBtPBwfHsPDjLzP0ZTSWm-90oXk7STULaRCtsUUrNMGxXEs7dWlYX9rmHIpcG1dKGuk3XUtmgV_M1QtDWa4NPWD3cPCm86R74DVLtdGujaQhPF8i77jfA4DrZWgtghkwgvrPEVWyk4mTbmHuQ8S5STMgQ8SFSiDEwqfLyLVFkJ7aLMf7byP03AhDGpFmhe5bgBfGXcebKJo0YcnSvcBoB3bUHVochkGxwQ0jGLcSV8dqIFuhKKSUxI_DSiomLW08cIKKQLxdSBeIAKvjaFwQyHpUsTEbpCa2nmY_ushLjx6rlDnP8st2mAlBiBeP7K8GJ6cxz2DWe21tb4nT0MrK-lyYVjj_eBrJQ12BxYhbffUwXu0deFsGnlYkYKTJeraBYOElMqhMXUVnGWIhyxXg-tjXUs9XUAmi2JyJHjG8TK1zugdTo5OL9j4jKVcF9rQ09n5eCSGsNUHLMNszHuY-Hp5eXJxgF1-GZ-fZEPYUwfDEY56GB9djHpYdipORZImJV0qJkUyeUtIfunfjQIzRtaT9zSh0OtFq3gycabGNKkrmjLOJKNLVcbF97__OcSb)

```mermaid
flowchart TD
    Q["Planner asks for a search"] --> B{"Conversation allowance<br/>admits an attempt?"}
    B -->|No| X["No search sent"]
    B -->|Yes: spend one attempt| T{"Destination chosen<br/>by the owner?"}
    T -->|No| U["Compose from this turn's<br/>user words only"]
    T -->|Yes| K["Compose from user words<br/>and eligible records"]
    U --> V["Build and bind the request"]
    K --> V
    V --> D{"Permission policy:<br/>lineage, stored-record use,<br/>grant, cost and risk"}
    D -->|Deny| X
    D -->|Allow| S["Check authority and spend;<br/>attempt search under deadline"]
    D -->|Confirm| P{"Can this conversation<br/>store a pending question?"}
    P -->|No| X
    P -->|Yes| W["Show exact query and destination;<br/>turn answers while read waits"]
    W -->|Yes or no| A{"Answer passes validation?<br/>See current limitation below"}
    A -->|No| X
    A -->|Valid no| X
    A -->|Valid yes and policy allows| S
    A -->|Policy refuses yes| X
    W -->|Withdraw or expire| X
    S --> R["Results, refusal, timeout<br/>or interruption feed the reply"]
    style S fill:#dcfce7,stroke:#16a34a,color:#14532d
    style W fill:#fef3c7,stroke:#d97706,color:#78350f
    style X fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
```

The map follows the main authorization flow once the operation is eligible for read servicing. An output channel with an unbounded audience, such as a loudspeaker, does not service these read requests. Missing configuration, failed query composition, invalid request binding or a failed audit write can also stop the flow. The green box is an **attempt to send the search**, not a promise of results. Query composition may itself call a configured model provider before any search-provider request is authorized.

## What information can enter the query?

The conversation allowance is checked and incremented **before** query composition. A refused, failed or parked attempt still consumes one; approval of that saved attempt does not consume a second. A new conversation has a new allowance.

A destination is **chosen** only through a recorded owner act. Configuring an account, granting permission to send, or approving one query does not make it chosen.

| Destination trust | What the query composer receives |
| --- | --- |
| Not chosen | The user's words in this turn, without memory records. |
| Chosen | Those words plus eligible records: records selected by retrieval and the conversation-history selection, and results that this turn's searches obtained at chosen destinations. |

“Eligible records” does not mean everything the assistant can access. A freshly fetched page or file is not directly added to this query supply merely because it was read during the turn. It can nevertheless affect the lineage check below, which examines a broader set of records available to the turn.

For a chosen destination, a record's [placement](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval)—including an owner-only restriction—does not remove it from the eligible query supply. The system's **Tier 0 secret values** are kept out of this supply; this is not a content scan that recognizes everything a person might call secret. Personal notes are eligible material. The search integration separately uses its credential to authenticate to the provider; that credential is not query text.

## When can a search run without asking?

A **standing recipient grant** is recorded permission covering this kind of call to its destination set during a time window. For a web search to use that grant automatically, all the following must hold:

| Check | What the implementation requires |
| --- | --- |
| Recipient permission | A current grant covers the request's destinations and call. |
| Outside-content lineage | The turn was not planned over recorded outside content, **or** the closed-loop exception holds. |
| Stored-record use | The query composer received no records, **or** the closed-loop exception holds. Internally this is the separate `coverage` check. |
| Other policy grounds | Off-device disclosure is the only remaining policy ground requiring confirmation. Unknown cost, or a risk or reversibility threshold, can still require a question. An outright denial remains a denial. |

**Lineage** records whether outside material could have influenced the request. It is computed from recorded provenance across the turn's supplied records, not by inspecting the final query for copied text. A query can therefore require approval even when its words contain no visible quotation from outside material.

### What “closed loop” means in this implementation

The exception requires an admitted attempt, a destination still recorded as chosen when the request is built, an intact conversation flag, and a passing check on every record then in view. That record check accepts:

- A record with no recorded outside-content ancestry.
- A result minted by this turn's own search at a chosen destination.
- A selected episode of this same conversation, whose earlier outside-content history is accounted for by the conversation flag.

Other records carrying outside-content ancestry fail the check. **This includes externally derived records retrieved from another conversation**, even if their original source was a chosen search. A failure lowers the conversation flag; it cannot become true again within that conversation. Thus a new conversation can lose the exception on its first turn through retrieval alone. [Tracked behavior: #2212](https://github.com/leonapivato/ai-assistant/issues/2212).

This is a check on recorded origin and conversation history. It does not establish that the search provider has already seen the information in the next query, that all earlier results came from this particular provider, or that a result's instructions are trustworthy.

## What happens when the policy asks?

A `CONFIRM` ruling causes the hub to try to save the exact query as a **parked read**: a durable question that the terminal or browser can present. The current limit is **one open parked read per conversation**. If another question is already open, or saving fails, the new read is not sent and no second question is created.

The turn itself continues and answers with the information it has. Other reads retain their existing sequential servicing order; waiting for an answer introduces no parallel-read scheduler. A saved question can be offered again after a hub restart.

Answering a question first checks its expiry, whether it has already been settled, the conversation and search availability, the recorded decision, and whether the saved request still binds to the same operation and account. Only an answer that passes those checks can settle it:

- **Yes:** the policy resolves the confirmation. If it allows the call, the hub dispatches the saved query without composing a replacement. Spend, authority and transport checks still apply. The results feed a new reply for the saved goal; the original reply remains in the conversation.
- **No:** the hub records a denial and sends nothing.
- **Withdraw or expire:** the pending read sends nothing. Withdrawal cancels the question without recording a permission denial.

Repeating an answer does not repeat the search. Approval alone neither chooses the provider nor establishes standing permission; remembering recipients is a separate optional act. A pending question survives a restart, but a crash after its answer has consumed it does not automatically retry the search.

**Current approval limitation:** a parked request recorded with `closed_loop=True` fails the binding check when answered: the resume path reconstructs that flag as false. It reports `operation_changed`, sends nothing and leaves the question open. This affects **both yes and no**, since binding is checked before either answer is applied; withdrawal remains available. It is tracked in [#2232](https://github.com/leonapivato/ai-assistant/issues/2232). The map's answer-validation branch includes this failure.

## What bounds the send?

The attempt uses the configured deadline and must pass the spend check where a ceiling is configured. These apply to automatic and approved searches alike. Timing out or cancelling after dispatch does not establish that nothing reached the provider. None of these outcomes refunds the conversation attempt.

Successful search results become temporary evidence records carrying provenance. The reply can use them, and the conversation records their outside-content ancestry. A result cannot itself change the configured destination or increase the allowance; those bounds do not judge whether a proposed query is useful.

## Example

Leonardo has chosen a provider and granted standing permission. In a conversation whose closed-loop checks pass, he asks for more information about a bike route mentioned in a retrieved personal note. The allowance first admits the attempt. The note can inform the query. With a known cost and no other policy ground requiring confirmation, the grant permits the search.

In another conversation, retrieval brings in an externally derived record from an older conversation. The record can inform a query to the chosen provider, but it also makes the closed-loop check fail. The grant cannot bypass that lineage requirement. If there is room for a pending question, the exact query is shown for approval. With the saved operation unchanged and all answer and send checks passing, yes dispatches it once and produces a follow-up reply.

If Leonardo has not chosen the provider, the composer receives only his words in this turn. Whether that narrower query runs automatically still depends on the grant, lineage and other policy checks; absence of destination trust is not itself a rule that every search must ask.

## Related decision work

[#2248](https://github.com/leonapivato/ai-assistant/issues/2248) collects proposed changes to these rules. This page describes the implementation above; those proposals are not part of its flow.

## Explore deeper

| Page | What you’ll understand |
| --- | --- |
| [Web search gates](https://github.com/leonapivato/ai-assistant/wiki/Web-search-gates) | Each gate’s conditions and outcomes, with current design problems and proposed changes distinguished. |

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) | How a ruling is recorded and answered for actions in general. |
| [Confirmation](https://github.com/leonapivato/ai-assistant/wiki/Confirmation) | What the owner is shown before answering. |
| [Supplied evidence](https://github.com/leonapivato/ai-assistant/wiki/Supplied-evidence) | Where search results go once they are records. |

<details>
<summary>Sources and verification</summary>

Implementation checked directly against source and existing tests at [7fbc7eac](https://github.com/leonapivato/ai-assistant/commit/7fbc7eac), on 2026-09-11. Verified against the remote main revision, the executable servicing, policy and resume branches, and their existing tests. This revision describes current behavior at the owner’s request, including the known contradiction between the closed-loop flag and resume. It does not propose a policy change. This is a source review, not a new live acceptance test.

- **Destination trust and what the query may contain:** [ADR-0238](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0238-a-destination-the-user-chose-may-be-told-what-the-turn-knows-and-the-searching-that-follows-runs-under-a-per-conversation-budget.md) §1–§3, [ADR-0242](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0242-the-act-that-trusts-a-destination-has-its-own-surface-and-a-search-that-did-not-happen-is-explained-in-the-reply.md) §1 (the choosing act), [ADR-0246](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0246-reach-does-not-bind-at-all-on-a-search-bound-to-a-destination-the-user-chose-and-the-supply-type-refuses-no-placement.md) §1–§2 (placement does not narrow the query; Tier 0 is excluded from query material). Checked against `SearchFooting.trusted` and `_search_supply` in `src/ai_assistant/orchestration/reads.py`.
- **Allowance:** ADR-0238 §8–§9; `SearchFooting.admit`.
- **Lineage and the closed loop:** [ADR-0181](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0181-an-egress-call-records-whether-it-was-planned-over-external-content.md) §5; ADR-0238 §5 (four conditions), §8 (the one-way mark), §15 (the negative arm). Checked against `ThresholdActionPolicy.decide` in `src/ai_assistant/permissions/policy.py`.
- **Grants and the question:** [ADR-0193](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0193-a-standing-recipient-grant-is-a-user-act-on-a-canonical-destination-set-and-never-covers-a-call-planned-over-external-content.md), [ADR-0235](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0235-the-establishing-act-rides-an-answer-to-a-confirmation-live-or-recorded-and-a-refused-search-reaches-the-user-as-history-and-not-as-work.md), [ADR-0244](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0244-a-confirm-on-a-search-parks-as-a-durable-question-and-the-answer-runs-that-exact-read-once.md) §1, §6–§7, §9–§11, §13. Checked against `SearchServicer.service` and `_park`.
- **Deadline and spend:** [ADR-0241](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0241-the-search-seam-is-handed-the-deadline-it-runs-under-and-an-expiry-is-an-outcome-of-its-own.md) §1; ADR-0194 §3–§4; `WebSearchEgress.search` in `src/ai_assistant/tools/web_search.py`.
- **Unresolved:** the closed loop's third condition on a store with prior outside content, [#2212](https://github.com/leonapivato/ai-assistant/issues/2212) and [#2248](https://github.com/leonapivato/ai-assistant/issues/2248); a parked question whose request was closed-loop, [#2232](https://github.com/leonapivato/ai-assistant/issues/2232). These issues track the work; no rule is amended by this explanation.

- **Executable paths and test evidence:** [query supply, allowance and parking](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/src/ai_assistant/orchestration/reads.py), [lineage and coverage](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/src/ai_assistant/orchestration/origin.py), [permission policy](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/src/ai_assistant/permissions/policy.py), [answer validation and cancellation](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/src/ai_assistant/orchestration/parked_reads.py), [binding reconstruction](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/src/ai_assistant/tools/egress_binder.py), [closed-loop tests](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/tests/orchestration/test_closed_loop.py), [parked-read tests](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/tests/orchestration/test_engine_parked_reads.py).

</details>
