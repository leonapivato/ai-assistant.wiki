[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → **Planning and execution**

**How does the hub turn a proposed plan into permitted work and a trustworthy account of the result?**

The **planner** proposes what to do using the request, available context, and information supplied to it. **Orchestration** is the code that coordinates the work: it calls the planner, services requests for information, takes action steps through selection and permissions, and arranges the reply. The planner's proposal is neither authorization to act nor evidence that anything happened.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJylVEtvGjEQ_isj59ALtGoa0gpVqVB4pIciBK0Sic1hsAfWwuvZ2l4Iyua_V_aGkE17K6dlPfM95hvvo5CsSPTF2vBe5ugC_BxmFgDg-zITc_pdkQ-AVoFkG-ghZOIeut0rmDVVvlptHJY5zG6WmZgZtFbbTSbum-P4mx0PyH1duQ9X8Tkhchk0WzTgCBW4hqvdGqnqCYacHNBOK7KSapgvM3Gdk9wmGE9upyUlFN9qnyelw8doZKc9QcgJSoP2WyaeTmVD6L7vXtXXbJWOinyCNbrQwQMaw_v6aJesah4aZVNuaSdVw3iZibGOriJRMvwDD2l6qC142pFDAz5QeRI7PKKtK5e8uqhXs61h3FSMU8XMccmeFARmA3t22xqmb4IY3S0zMXogWUUvrXlM09yYPYGlhwBk9EavDCU1x2AXy0wsyJAMgA3Pmh2EXPtj2QlwkVQ11aRAojE1TJaZGJSlOUBJrtA--gBXGWqHM0m9A78FLEvHOzQ13C4zcYs6PFMSVJ7cOw-KZBpHC-A2Afzy5ACt35OrYfIXfEyPVArUkWSnYkajlwnRqxPgKkguqEUySjMZREvek_fgyFcm3YiU7T6nFFjMAiTaFLS2Ff3D65zWlY_8g7cTnDL4SgeMWaSRR_uaFKzi7ZNolVYYyLdaB41Dy0lAzAYKPEDpWFJkmb5Z2ekLVSyNWl9Kr-NicBF3CxzF6PY65MngcWpAx5UClJIre7qpjZDYbyhQB0qMNjvRhA9clonh9RpP-bTAUUTa6VTzvMvhYAhmsNbG9M_UinBNHR8cb6l_dt67_ESrjmTDrn_28fN5r3fRartp-izbU9PlxeeLL6vnv929ViHvn5cPxxcKfY7O4aHfg95rsNHdf4KJjijIFaiV6D-KkFMRv7aK1liZIJ46AqvAi4OVoh9cRR1RlTHpocaNw6J5-fQHMKbWAw)

```mermaid
flowchart TD
    I["Request and context"] --> P
    subgraph PH["Planning"]
        P["Planner<br/>Plan and optional read request"]
        P -->|Gather evidence| R["Check and service reads"]
        R --> D{"Revise the plan?"}
        D -.->|Conditions and limits allow| P
    end
    P -->|No read requested| F["Final plan<br/>May contain several steps"]
    D -->|No further revision| F
    F -->|Proposed tool work| N
    subgraph EX["Execution"]
        N["Choose next eligible step"] --> S["Select a tool for this step"]
        S -->|Selected call| G["Apply permission rules"]
        G -->|Ask approval| W["Wait for the user's decision"]
        W -->|User answer| G
        G -->|Allowed and recorded| E["Execute and record outcome"]
        E --> A["Assess result and<br/>whether work can continue"]
        G -->|Refused| A
        S -->|No suitable tool or tied best candidates| A
        A -->|Another step may proceed| N
    end
    N -->|No step can proceed| C["Compose reply with<br/>recorded execution account"]
    A -->|Complete, paused, or stopped| C
    F -->|No tool work proposed| C

    style P fill:#dbeafe,stroke:#2563eb,color:#172554
    style PH fill:none,stroke:#64748b,stroke-width:2px,stroke-dasharray:5 5
    style EX fill:none,stroke:#64748b,stroke-width:2px,stroke-dasharray:5 5
```

The boxes show stages coordinated inside the hub, not separate services. Arrows show the order of work. A planner response can contain **both proposed tool work and a request for evidence**. When no read is requested, the plan proceeds directly. When a read is requested, orchestration services it and either calls the planner again under the revision rules or proceeds with the existing plan. The final plan then determines what tool work is considered; a plan proposing none proceeds to the reply.

The first dotted box groups planning and evidence gathering; the second groups execution across the plan's steps. **The revision decision follows read servicing**: orchestration assesses what the read returned and whether another planning pass is allowed. Checks that determine whether a read may run happen before it; a refused read provides no basis for revision. “Check and service reads” includes those checks and the possibility of returning without new evidence.

**Final plan means the plan being used, not necessarily a plan revised using every piece of evidence gathered.** Information from the last read remains available when composing the reply, even if no further planning pass is allowed. This is an information dependency, not a shortcut past the final plan or execution.

The distinction is how work is handled, not whether it reads or changes something. A read request supplies evidence for planning or answering; a plan step goes through tool selection and recorded execution. A tool can retrieve information too. Each read follows its own access and disclosure rules even though it is drawn separately from the tool work's permission check.

The returns have different meanings. Planning may revise after a read. Approval returns to the decision for the same step. The execution loop considers another eligible step in the existing plan, preserving earlier results. It does not re-run completed steps, cycle through alternative tools, or automatically return to the planner.

The execution loop expresses the adopted dependent-workflow direction in [#2171](https://github.com/leonapivato/ai-assistant/issues/2171), with recovery and steering in [#2172](https://github.com/leonapivato/ai-assistant/issues/2172) and [#2173](https://github.com/leonapivato/ai-assistant/issues/2173). The exact dependency, failure-continuation, and workflow-approval contracts remain to be ratified; the arrows do not settle those choices.

## How it works

**The planner proposes; it does not operate tools.** It describes steps in terms of capabilities—what needs doing—rather than choosing an implementation to invoke. It may instead propose no action, because the request can be answered from available information or no advertised capability can perform the requested act. Those two reasons should lead to different explanations to the user.

**More information can change the proposal.** Orchestration services the planner's supported read requests under the applicable rules. When the conditions below hold, it calls the planner again. A revision is a new plan; it does not overwrite the earlier decision.

**A missing detail and missing permission are different problems.** “How far are you willing to travel?” clarifies the goal and can be answered in a later conversational turn. “May I make this booking?” concerns a particular action. The approval path in the diagram is for the latter; the hub keeps the pending decision tied to the call it concerns. An answer about travel distance cannot substitute for booking approval.

**Selection finds a tool; permissions determine whether it may run.** A capability name alone is insufficient. The hub needs a suitable tool and valid arguments, and it must resolve the applicable permission decision before execution. A rule may allow the call without another prompt, require the user's approval, or refuse it. For a call that discloses information, authorization also covers the destination and payload. Changing the proposed call cannot silently reuse permission for the old one.

**Several plan steps and several candidate tools are different.** The execution loop chooses a step whose prerequisites allow it to proceed, then selects a tool for that step. Selection chooses the one candidate that ranks ahead of all others under the declared selection rules. If the best candidates tie, it selects none; it does not choose whichever appears first or ask the user to break the tie. Once a tool has been selected and its permission decision recorded, that step does not switch to the next candidate on refusal or failure.

**Each result determines whether execution can continue.** The return arrow goes through an assessment, not straight to the next numbered step. A step needing a reservation reference cannot proceed merely because the preceding booking attempt ended. An independent step might remain useful, but continuing after a failure requires the workflow's continuation rules. An uncertain effect must be reconciled or remain explicitly unresolved. Advancing within the existing plan, retrying a call, and choosing a replacement action are separate decisions; [design note #2202](https://github.com/leonapivato/ai-assistant/issues/2202) explores fallback planning within the broader workflow requirements.

**Execution establishes what happened.** The hub records a claim before invoking the tool, then records the outcome. Successful, failed, and indeterminate outcomes are different facts. If an interrupted action may have taken effect, the hub must preserve that uncertainty rather than automatically retrying and risking a duplicate action. Retry and recovery rules belong to deterministic execution code, not model judgment.

**The reply explains the record.** The composing stage receives the available evidence and an account of actions, including steps that were not driven. The client displays the execution account alongside the prose. A fluent answer cannot turn an unexecuted plan into a completed action, and a failure to compose an answer does not undo a successful action.

## When does the planner get another pass?

Another pass requires a requested read to be permitted and completed, and to contribute something that qualifies for reconsideration. Usually that means at least one record the planner did not already have. There is one specific exception: a completed structured search of the owner's records that returns nothing can also justify revision. For example, finding no records for a particular time window gives the planner a reason to reconsider that window. A failed read or records that are all duplicates do not satisfy this condition; an empty web search does not receive the structured-read exception.

The operation must also allow revision, and both its planning-count limit and time budget must leave room. These conditions are enforced by orchestration. The planner's desire for more information cannot override them, and orchestration cannot invent a broader search in place of the one requested.

The governing rule allows **one revision per turn**. A read requested by that revised plan can still supply evidence for the reply, but it cannot trigger a third planning pass. The time budget controls whether another pass may start; it does not cancel a planning call already in progress. Exact operation budgets are recorded in the sources below.

Stopping revision means proceeding with the plan and evidence available, still subject to selection and permissions. It does not establish that the user's goal is complete or that every question has been answered. If the count or time limit stops the process while the planner is still requesting information, the reply is instructed to explain that it could not finish gathering information.

How an execution failure should trigger a backup plan is a separate design question, recorded in [design note #2202](https://github.com/leonapivato/ai-assistant/issues/2202). The read-revision rules above do not authorize that additional loop.

## Example

For the meteor-shower outing, the planner may request information about forecasts and places to observe. The hub services permitted reads; if the revision conditions hold, the additional information lets the planner revise its proposal. If the evidence remains insufficient, the reply should explain that limitation rather than promise clear skies.

When you later ask to reserve a particular campsite and add the confirmed booking to your calendar, the plan contains dependent work. Execution first selects and authorizes the booking tool. After a confirmed reservation, it can consider the calendar step using the booking details, with that step's own selection and permission checks. A failed or uncertain booking does not supply a confirmed reservation for the calendar entry. The loop must assess that result before continuing.

A confirmed reservation supports “Your campsite is booked.” A refusal supports “The booking was not made.” An interrupted request with an unknown outcome supports “I couldn't confirm whether the booking went through.” Choosing another campsite or reconciling an uncertain booking needs an explicit next step; neither follows merely because the assistant wants to complete the plan.

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Request lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle) | How requests, questions, and outcomes cross between the client, hub, and capabilities. |

<details>
<summary>Sources and verification</summary>

Implementation and governing clauses inspected at [4e150836](https://github.com/leonapivato/ai-assistant/commit/4e150836f0a3b95352d36ce98bd41b123aecfef9), on 2026-09-10. This is a source review, not an end-to-end workflow test.

The two phases combine ratified planning and per-step execution boundaries with the adopted dependent-workflow requirements in [#1908, milestone 33](https://github.com/leonapivato/ai-assistant/issues/1908), [#2171](https://github.com/leonapivato/ai-assistant/issues/2171), [#2172](https://github.com/leonapivato/ai-assistant/issues/2172), and [#2173](https://github.com/leonapivato/ai-assistant/issues/2173). The execution return is an explanation of that intended workflow, not evidence that its missing contracts have been ratified. The inspected engine drives at most the first step of the final plan. [ADR-0014](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0014-planning-model.md) §7 defers step-dependency design; [ADR-0170](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0170-a-reply-is-not-a-tool-the-turn-composes-its-answer-and-the-outcome-carries-it.md) §5 preserves the first-step limit until plan driving lands. Its parenthetical issue number #242 resolves to an unrelated, closed confirmation-recovery issue; it is not the workflow tracker.

The diagram places the revision check after read servicing and preserves the no-request exit. [ADR-0228](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0228-a-serviced-read-may-revise-the-plan-once-and-the-turn-stops-looking-at-a-bound-or-a-deadline.md) §§2–4, as partially superseded by [ADR-0240](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0240-the-planner-asks-by-window-and-label-and-an-empty-structured-read-sends-it-back-to-plan.md) §6, allows at most two planner calls per turn. The planning-start budget is 20 seconds for converse and converse_streaming; converse_spoken declares none. The guard does not cancel a planner call already in flight. When it stops revision, the existing plan and accumulated evidence proceed to later stages; the last read can inform the reply without informing a new plan.

- **Proposal and reads:** [ADR-0014](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0014-planning-model.md), [ADR-0047](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0047-the-model-backed-planner.md), [ADR-0176](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0176-a-planner-may-decline-to-name-a-capability-and-the-decline-is-asserted-rather-than-empty.md), [ADR-0211](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0211-the-planner-is-told-which-capabilities-exist-and-an-act-nothing-advertises-is-declined.md), [ADR-0226](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0226-the-planner-names-one-more-read-beside-its-plan-and-the-loop-services-it-into-the-supply.md), [ADR-0228](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0228-a-serviced-read-may-revise-the-plan-once-and-the-turn-stops-looking-at-a-bound-or-a-deadline.md) and [ADR-0240](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0240-the-planner-asks-by-window-and-label-and-an-empty-structured-read-sends-it-back-to-plan.md). Checked against [planner](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/planning/planner.py) and [orchestration loop](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/loop.py).
- **Read authorization:** [ADR-0231](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0231-the-planner-asks-for-a-search-the-turns-own-words-compose-it-and-the-results-come-back-as-records.md), including its supersessions in [ADR-0235](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0235-the-establishing-act-rides-an-answer-to-a-confirmation-live-or-recorded-and-a-refused-search-reaches-the-user-as-history-and-not-as-work.md), [ADR-0238](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0238-a-destination-the-user-chose-may-be-told-what-the-turn-knows-and-the-searching-that-follows-runs-under-a-per-conversation-budget.md), [ADR-0241](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0241-the-search-seam-is-handed-the-deadline-it-runs-under-and-an-expiry-is-an-outcome-of-its-own.md), [ADR-0242](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0242-the-act-that-trusts-a-destination-has-its-own-surface-and-a-search-that-did-not-happen-is-explained-in-the-reply.md). The search servicer does not park for approval; its send needs recorded authorization. Checked against [read servicing](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/reads.py).
- **Per-step selection and permission:** [ADR-0037](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0037-joining-selection-permission-and-execution.md) §§2–4, [ADR-0144](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0144-selection-prefers-the-least-severe-capable-declaration-and-opens-no-question-of-its-own.md) §§1, 5–6, [ADR-0145](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0145-arguments-are-checked-before-anyone-is-asked-and-one-dialect-is-read.md), and [ADR-0148](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0148-an-egress-call-is-authorised-as-one-whole-and-nothing-in-it-moves-after-the-ruling.md). Checked against [selection](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/selection.py) and [step runner](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/runner.py). A recorded choice is not replaced with the next tool after refusal or failure.
- **Execution and recovery:** [ADR-0014](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0014-planning-model.md) §4, [ADR-0029](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0029-the-tool-invocation-contract.md) and its invocation-ledger supersession [ADR-0192](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0192-an-authorisation-is-spent-by-the-act-it-authorises-and-the-trail-gains-an-invocation-row.md). Checked against [executor](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/executor.py) and [engine](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/engine.py).
- **Reporting:** [ADR-0170](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0170-a-reply-is-not-a-tool-the-turn-composes-its-answer-and-the-outcome-carries-it.md) §§5–6 and [ADR-0084](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0084-the-local-api-and-the-cli-as-a-client.md) §8, including their recorded supersessions. Checked against [reply composition](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/composing.py) and [client rendering](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/interfaces/cli.py).

The exact contracts for dependency references, value transfer, continuation after failures, workflow approval, and recovery remain the work named in #2171–#2173. [Design note #2202](https://github.com/leonapivato/ai-assistant/issues/2202) contributes fallback questions to that work. The outing illustrates responsibilities without specifying a booking integration.

</details>
