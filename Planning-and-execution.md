[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → **Planning and execution**

**How does the hub turn a proposed plan into permitted work and a trustworthy account of the result?**

The **planner** proposes what to do using the request, available context, and information supplied to it. **Orchestration** is the code that coordinates the work: it calls the planner, services requests for information, takes action steps through selection and permissions, and arranges the reply. The planner's proposal is neither authorization to act nor evidence that anything happened.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJxdVMFy2jAU_JU3yqEXaKdpSDqeTjoZCKSHpgy0k4Odw0N6YA2y5D7JEAbn3zuSA4T6JMu7-3bXsvdCOkUiE0vjtrJEDvB7VFgAgB95IWb0tyEfAK0C6Wygl1CIZ-j3b2HaoXyzWDHWJUwf8kJMDVqr7SoRaKMVWUmwwlASa7sqxHPHitf0gCf-tuBPt3GdeK4O2lk0wIQKuLNwTo0O2kmSPY5pYZYXYliSXCcZT7zRkpKKP6PPUoDRPubbaE8QSoLaoP1eiNcTbAT9j_3bduis0tGRT7JGVzp4QGPctj20QFZ1i87ZozvzTqqFcV6IsY6p4qAU-CfuUqmoLXjaEKMBH6g-mR0d1JYNp6wc_WpnWxh3iHFC_LKUmOBLt7VQElML87wQczIkAyAE5wwsHUMotU_Y45B5kuiQpECiMS1M8kLc1bXZQU1caR-HAjeGTuYmiXfn14B1zW6DpoWnvBBPqMPbKILGE3_woEgm30fyUyL_8cSA1m-JW5icycZ6SaXGmaRjFUu8zwtx_0KyCfTuCbgmSFfRUfw-vd9hPA2uqp2PZyBG2epQpuYPikBJLGZDKV1jw3_pZrRsfJw8fN_VowPf6IALQ12xMawmBYv4rUi0SisM5I-08YGW0FvHa6jZRWed9NunFHaGYApLbUx2oRaES-r5wG5N2cXl4PoLLXrSGcfZxeeby8Hg6oz20PGssyfS9dXN1dfF221_q1Uos8v65bCh0JfIjLtsAAPRExVxhVqJbC9CSVX8LShaYmOCeO0JbIKb76wUWeCGeqKpY8iRxhVj1W2-_gOH4mvl)

```mermaid
flowchart TD
    I["Request and context"] --> P
    subgraph PH["Planning and evidence gathering"]
        P["Planner<br/>Plan and optional read request"]
        P -->|Gather evidence| R["Check and service reads"]
        R --> D{"Revise the plan?"}
        D -.->|Conditions and limits allow| P
    end
    P -->|No read requested| F["Final plan<br/>May contain several steps"]
    D -->|No further revision| F
    F -->|One step shown here| S["Select a tool for this step"]
    S -->|Selected call| G["Apply permission rules"]
    G -->|Ask approval| W["Wait for the user's decision"]
    W -->|User answer| G
    G -->|Allowed and recorded| E["Execute and record outcome"]
    E --> C["Compose reply with<br/>recorded execution account"]
    G -->|Refused| C
    S -->|No suitable tool or tied best candidates| C
    F -->|No tool work proposed| C

    style P fill:#dbeafe,stroke:#2563eb,color:#172554
    style PH fill:none,stroke:#64748b,stroke-width:2px,stroke-dasharray:5 5
```

The boxes show stages coordinated inside the hub, not separate services. Arrows show the order of work. A planner response can contain **both proposed tool work and a request for evidence**. When no read is requested, the plan proceeds directly. When a read is requested, orchestration services it and either calls the planner again under the revision rules or proceeds with the existing plan. The final plan then determines what tool work is considered; a plan proposing none proceeds to the reply.

The dotted boundary groups planning and evidence gathering. **The revision decision follows read servicing**: orchestration assesses what the read returned and whether another planning pass is allowed. Checks that determine whether a read may run happen before it; a refused read provides no basis for revision. “Check and service reads” includes those checks and the possibility of returning without new evidence.

**Final plan means the plan being used, not necessarily a plan revised using every piece of evidence gathered.** Information from the last read remains available when composing the reply, even if no further planning pass is allowed. This is an information dependency, not a shortcut past the final plan or execution.

The distinction is how work is handled, not whether it reads or changes something. A read request supplies evidence for planning or answering; a plan step goes through tool selection and recorded execution. A tool can retrieve information too. Each read follows its own access and disclosure rules even though it is drawn separately from the tool work's permission check.

The dotted return is a **bounded planning revision after a read**. The approval return resolves a recorded permission request. Neither is an instruction to keep acting until the model decides it is finished. There is deliberately no automatic arrow from execution back to the planner.

## How it works

**The planner proposes; it does not operate tools.** It describes steps in terms of capabilities—what needs doing—rather than choosing an implementation to invoke. It may instead propose no action, because the request can be answered from available information or no advertised capability can perform the requested act. Those two reasons should lead to different explanations to the user.

**More information can change the proposal.** Orchestration services the planner's supported read requests under the applicable rules. When the conditions below hold, it calls the planner again. A revision is a new plan; it does not overwrite the earlier decision.

**A missing detail and missing permission are different problems.** “How far are you willing to travel?” clarifies the goal and can be answered in a later conversational turn. “May I make this booking?” concerns a particular action. The approval path in the diagram is for the latter; the hub keeps the pending decision tied to the call it concerns. An answer about travel distance cannot substitute for booking approval.

**Selection finds a tool; permissions determine whether it may run.** A capability name alone is insufficient. The hub needs a suitable tool and valid arguments, and it must resolve the applicable permission decision before execution. A rule may allow the call without another prompt, require the user's approval, or refuse it. For a call that discloses information, authorization also covers the destination and payload. Changing the proposed call cannot silently reuse permission for the old one.

**Several plan steps and several candidate tools are different.** A plan can contain several steps, while several tools may offer the capability needed by one step. The execution path here follows one step through selection. Selection chooses the one candidate that ranks ahead of all others under the declared selection rules. If the best candidates tie, it selects none; it does not choose whichever appears first or ask the user to break the tie. Once a tool has been selected and its permission decision recorded, that step does not switch to the next candidate on refusal or failure.

Driving a sequence of steps also requires rules for dependencies and for what may continue after a failure. This map does not specify that policy. Advancing to a different planned step, retrying the same call, and choosing a replacement action are separate decisions; the fallback question is recorded in [design note #2202](https://github.com/leonapivato/ai-assistant/issues/2202).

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

The read-to-final-plan flow was rechecked on 2026-09-10 against [orchestration at 4e150836](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/loop.py), including the no-request exit, revision guard, and returned plan with accumulated evidence. ADR-0228 §§2–3, read with ADR-0240, requires proceeding with the existing plan when revision conditions fail and lets the second plan's read inform the reply without a third planner call. These governing clauses are unchanged at this revision. The phase boundary and post-servicing decision were checked against the same control flow. Tool-candidate ties and the prohibition on reselecting a step after a recorded decision were checked against ADR-0144 §§1, 5–6 and [selection code at this revision](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/selection.py). The engine still drives at most the final plan's first step; ADR-0014 §7 defers dependency and parallel-execution design, and #242 tracks broader plan driving.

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
