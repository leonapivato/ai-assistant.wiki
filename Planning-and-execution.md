[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → **Planning and execution**

**How does the hub turn a proposed plan into permitted work and a trustworthy account of the result?**

The **planner** proposes what to do using the request, available context, and information supplied to it. **Orchestration** is the code that coordinates the work: it calls the planner, services requests for information, takes action steps through selection and permissions, and arranges the reply. The planner's proposal is neither authorization to act nor evidence that anything happened.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJxdU01v2kAQ_Suj5dALtGpaWglVSBEB1AtC0CoHO4dld1xWWe-Y2VkIivPfK69TQnqz7Pcx7834WRmyqCaq8nQye80Cv-7KAADwsyjVBg8Jo4AOFgwFwScp1QOMRlNYF6Vaex0C8o8df5p2zxlHjTgK2gOjtsC9QqkeetV1R26XWvbIgEdnMRhsYVOUaot8dAahQa6dCNqsEC_UDYw-jqbt_JUEh6S9qxzGbOtd7SSC9p5OLayv3Vb0bha0LSyKUi1cN2Xjdbi26PFV4jwh49FFR6GFRY9YZMSaqaGIFoTIw4n4sYVtjuDRCGiIyYneecyAi_w2k3sQWjDa-xaWRalum8af--CxswNOHt-SLzPvNj6Cbhqmo_Yt3BelutdOoCIG2SOkiPwhgkWTJ76Q7zP5d0QGHeIJuYXlO9muMbS5REZDbLuC5kWp5k9okuDVF6Akhmq8iM_zLcyKUs2o7ioBxi7Kyck-n8U_RcAs1mXTxlAK8l-6DVYpds6z665W9FYlMaTgDgnB7Ml1VzO73smK3rYBzeuCMqZHRTl7hDVUzvvJwO5QVziMwvSIk8HN-NsX3A0NeeLJ4PP3m_H4qxqqGrnWzqrJs5I91t2PYrHSyYt6GSqdhLbnYNREOOFQpcZqwTun_7Cu-5cvfwFXTCCO)

```mermaid
flowchart TD
    I["Request and context"] --> P["Planner<br/>Plan and optional read request"]
    P -->|Gather evidence| R["Service permitted reads"]
    R -.->|Evidence qualifies and limits allow| P
    P -->|No read requested| F["Final plan"]
    R -->|No further revision| F
    F -->|Proposed tool work| S["Select a suitable tool"]
    S -->|Selected call| G["Apply permission rules"]
    G -->|Ask approval| W["Wait for the user's decision"]
    W -->|User answer| G
    G -->|Allowed and recorded| E["Execute and record outcome"]
    E --> C["Compose reply with<br/>recorded execution account"]
    G -->|Refused| C
    S -->|No suitable or unique choice| C
    F -->|No tool work proposed| C

    style P fill:#dbeafe,stroke:#2563eb,color:#172554
```

The boxes show stages coordinated inside the hub, not separate services. Arrows show the order of work. A planner response can contain **both proposed tool work and a request for evidence**. When no read is requested, the plan proceeds directly. When a read is requested, orchestration services it and either calls the planner again under the revision rules or proceeds with the existing plan. The final plan then determines what tool work is considered; a plan proposing none proceeds to the reply.

**Final plan means the plan being used, not necessarily a plan revised using every piece of evidence gathered.** Information from the last read remains available when composing the reply, even if no further planning pass is allowed. This is an information dependency, not a shortcut past the final plan or execution.

The distinction is how work is handled, not whether it reads or changes something. A read request supplies evidence for planning or answering; a plan step goes through tool selection and recorded execution. A tool can retrieve information too. Each read follows its own access and disclosure rules even though it is drawn separately from the tool work's permission check.

The dotted return is a **bounded planning revision after a read**. The approval return resolves a recorded permission request. Neither is an instruction to keep acting until the model decides it is finished. There is deliberately no automatic arrow from execution back to the planner.

## How it works

**The planner proposes; it does not operate tools.** It describes steps in terms of capabilities—what needs doing—rather than choosing an implementation to invoke. It may instead propose no action, because the request can be answered from available information or no advertised capability can perform the requested act. Those two reasons should lead to different explanations to the user.

**More information can change the proposal.** Orchestration services the planner's supported read requests under the applicable rules. When the conditions below hold, it calls the planner again. A revision is a new plan; it does not overwrite the earlier decision.

**A missing detail and missing permission are different problems.** “How far are you willing to travel?” clarifies the goal and can be answered in a later conversational turn. “May I make this booking?” concerns a particular action. The approval path in the diagram is for the latter; the hub keeps the pending decision tied to the call it concerns. An answer about travel distance cannot substitute for booking approval.

**Selection finds a tool; permissions determine whether it may run.** A capability name alone is insufficient. The hub needs a suitable tool and valid arguments, and it must resolve the applicable permission decision before execution. A rule may allow the call without another prompt, require the user's approval, or refuse it. For a call that discloses information, authorization also covers the destination and payload. Changing the proposed call cannot silently reuse permission for the old one.

**Execution establishes what happened.** The hub records a claim before invoking the tool, then records the outcome. Successful, failed, and indeterminate outcomes are different facts. If an interrupted action may have taken effect, the hub must preserve that uncertainty rather than automatically retrying and risking a duplicate action. Retry and recovery rules belong to deterministic execution code, not model judgment.

**The reply explains the record.** The composing stage receives the available evidence and an account of actions, including steps that were not driven. The client displays the execution account alongside the prose. A fluent answer cannot turn an unexecuted plan into a completed action, and a failure to compose an answer does not undo a successful action.

## When does the planner get another pass?

Another pass requires a requested read to be permitted and completed, and to contribute something that qualifies for reconsideration. Usually that means at least one record the planner did not already have. There is one specific exception: a completed structured search of the owner's records that returns nothing can also justify revision. For example, finding no records for a particular time window gives the planner a reason to reconsider that window. A failed read or records that are all duplicates do not satisfy this condition; an empty web search does not receive the structured-read exception.

The operation must also allow revision, and both its planning-count limit and time budget must leave room. These conditions are enforced by orchestration. The planner's desire for more information cannot override them, and orchestration cannot invent a broader search in place of the one requested.

The governing rule allows **one revision per turn**. A read requested by that revised plan can still supply evidence for the reply, but it cannot trigger a third planning pass. The time budget controls whether another pass may start; it does not cancel a planning call already in progress. Exact operation budgets are recorded in the sources below.

Stopping revision means proceeding with the plan and evidence available, still subject to selection and permissions. It does not establish that the user's goal is complete or that every question has been answered. If the count or time limit stops the process while the planner is still requesting information, the reply is instructed to explain that it could not finish gathering information.

Whether an execution failure should trigger a backup plan is a separate open question, recorded in [design note #2202](https://github.com/leonapivato/ai-assistant/issues/2202). The read-revision rules above do not authorize that additional loop.

## Example

For the meteor-shower outing, the planner may request information about forecasts and places to observe. The hub services permitted reads; if the revision conditions hold, the additional information lets the planner revise its proposal. If the evidence remains insufficient, the reply should explain that limitation rather than promise clear skies.

When you later ask to reserve a particular campsite, the planner proposes the needed action. Selection and permissions determine whether a suitable booking tool may carry it out. If approval is required, the hub waits for your decision about that booking before proceeding.

A confirmed reservation supports “Your campsite is booked.” A refusal supports “The booking was not made.” An interrupted request with an unknown outcome supports “I couldn't confirm whether the booking went through.” Choosing another campsite or reconciling an uncertain booking needs an explicit next step; neither follows merely because the assistant wants to complete the plan.

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Request lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle) | How requests, questions, and outcomes cross between the client, hub, and capabilities. |

<details>
<summary>Sources and verification</summary>

The read-to-final-plan flow was rechecked on 2026-09-10 against [orchestration at 4e150836](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/loop.py), including the no-request exit, revision guard, and returned plan with accumulated evidence. ADR-0228 §§2–3, read with ADR-0240, requires proceeding with the existing plan when revision conditions fail and lets the second plan's read inform the reply without a third planner call. These governing clauses are unchanged at this revision.

Implementation inspected at [b9bac0a7](https://github.com/leonapivato/ai-assistant/commit/b9bac0a79c34dd43609cab087e3e5053ea6fd295), on 2026-09-10 (UTC). This is a source review, not an end-to-end booking test.

The map separates the read/revision path from driving an action step. [ADR-0228](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0228-a-serviced-read-may-revise-the-plan-once-and-the-turn-stops-looking-at-a-bound-or-a-deadline.md) §§2–4 permits at most two planner calls per turn and gates revision by the operation's planning budget; [ADR-0240](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0240-the-planner-asks-by-window-and-label-and-an-empty-structured-read-sends-it-back-to-plan.md) §6 expands the empty-structured-read condition without raising that bound. ADR-0228 §4 declares a 20-second planning-start budget for converse and converse_streaming, measured from entry into the turn loop; converse_spoken declares no revision budget. Equality with the budget stops a new pass, and an in-flight planner call is not cancelled by this guard. The conditions were rechecked against LearningLoop._stop_reason and the planner's optional read_request envelope at this revision. The inspected engine drives at most the first action step of the final plan. Multi-step plan driving, dependencies, and cancellation are tracked in [#242](https://github.com/leonapivato/ai-assistant/issues/242); no execution-to-planner loop is inferred from the read loop. A broader action-driven replanning mechanism needs its own governing decision.

Planner reads have their own rules. [ADR-0226](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0226-the-planner-names-one-more-read-beside-its-plan-and-the-loop-services-it-into-the-supply.md) and [ADR-0231](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0231-the-planner-asks-for-a-search-the-turns-own-words-compose-it-and-the-results-come-back-as-records.md) distinguish read requests from action steps; the web-search send still needs recorded authorization. The search servicer does not park for approval. The later authorization and reporting changes in [ADR-0235](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0235-the-establishing-act-rides-an-answer-to-a-confirmation-live-or-recorded-and-a-refused-search-reaches-the-user-as-history-and-not-as-work.md), [ADR-0238](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0238-a-destination-the-user-chose-may-be-told-what-the-turn-knows-and-the-searching-that-follows-runs-under-a-per-conversation-budget.md), [ADR-0241](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0241-the-search-seam-is-handed-the-deadline-it-runs-under-and-an-expiry-is-an-outcome-of-its-own.md) and [ADR-0242](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0242-the-act-that-trusts-a-destination-has-its-own-surface-and-a-search-that-did-not-happen-is-explained-in-the-reply.md) do not turn it into the action-confirmation path shown here.

- **Proposal:** [ADR-0014](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0014-planning-model.md) §§2–4 and [ADR-0047](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0047-the-model-backed-planner.md), read with [ADR-0176](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0176-a-planner-may-decline-to-name-a-capability-and-the-decline-is-asserted-rather-than-empty.md) and [ADR-0211](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0211-the-planner-is-told-which-capabilities-exist-and-an-act-nothing-advertises-is-declined.md). Checked against [planner](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/src/ai_assistant/planning/planner.py).
- **Read and revision:** [ADR-0228](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0228-a-serviced-read-may-revise-the-plan-once-and-the-turn-stops-looking-at-a-bound-or-a-deadline.md) and [ADR-0240](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0240-the-planner-asks-by-window-and-label-and-an-empty-structured-read-sends-it-back-to-plan.md), checked against [orchestration loop](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/src/ai_assistant/orchestration/loop.py) and [read servicing](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/src/ai_assistant/orchestration/reads.py).
- **Selection and permission:** [ADR-0037](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0037-joining-selection-permission-and-execution.md) §§2–4, its selection supersession [ADR-0144](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0144-selection-prefers-the-least-severe-capable-declaration-and-opens-no-question-of-its-own.md), argument validation in [ADR-0145](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0145-arguments-are-checked-before-anyone-is-asked-and-one-dialect-is-read.md), and whole-call binding in [ADR-0148](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0148-an-egress-call-is-authorised-as-one-whole-and-nothing-in-it-moves-after-the-ruling.md). Checked against [step runner](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/src/ai_assistant/orchestration/runner.py).
- **Execution and uncertainty:** [ADR-0014](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0014-planning-model.md) §4, [ADR-0029](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0029-the-tool-invocation-contract.md) and its invocation-ledger supersession [ADR-0192](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0192-an-authorisation-is-spent-by-the-act-it-authorises-and-the-trail-gains-an-invocation-row.md). Checked against [executor](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/src/ai_assistant/orchestration/executor.py) and [engine](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/src/ai_assistant/orchestration/engine.py).
- **Reporting:** [ADR-0170](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0170-a-reply-is-not-a-tool-the-turn-composes-its-answer-and-the-outcome-carries-it.md) §§5–6 and [ADR-0084](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0084-the-local-api-and-the-cli-as-a-client.md) §8. Checked against [reply composition](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/src/ai_assistant/orchestration/composing.py) and [client rendering](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/src/ai_assistant/interfaces/cli.py). The recorded step account remains authoritative under the streaming and routed-outcome supersessions noted in ADR-0170.

The outing illustrates these responsibilities without specifying a booking provider or implying that a proposed integration exists. Uncertainty concerns what the recorded execution evidence establishes, not a guarantee that model-written prose is accurate.

</details>
