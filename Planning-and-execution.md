[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → **Planning and execution**

**How does the hub connect a proposed plan to permitted work and a trustworthy account of the result?**

The planner proposes what to do. Orchestration—the code coordinating the hub's work—gathers requested evidence, passes the final plan to execution, and arranges the result shown to the user. This page connects the two phases; their detailed decisions and loops live in [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) and [Execution](https://github.com/leonapivato/ai-assistant/wiki/Execution).

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJylk09vEzEQxb_KyLlmWTV_WmmFyiFNgAtEpRcU9zDxzmateG1jj5tGSb87WqcJRXCCo2f0e2_mjXwQytUkKtEYt1MtBoaHO2kBAD6vpLinH4kiA9oalLNMzyzFIxTFLSxXUiwNWqvt5v06lLcfkVsKQE-6JqsoMz447yLBzoWtFI8n4WXmFwcpFtqiAW_QQuMCcKsjcAo26z04ZzJ4Vqk_SPFyklj0EsfvFI8wX0kxfyaVWLsTOMMQ9uASAxm90WtDEJl8vAxwor-4I8zyjt7s87R0lgFUyiXLF2KeiXuKyXAEFyAQRmdfx8MUqe6rkZ33VB9hJu0JVEarLSxBipbZx6osN5rbtH6nXFcacha9fkJ2JeoCY9SR0XK501tdnsMdcEtFh14KkOKrJwvcUg6t70LuvDWb_4vZJcG_u_1K5g-72f_sVqCtC_rNO_TnyO6f3C6b5wqkSPH12V_hPETkvSFYQqONqQb1mrChYeTgtlQNRtPrMa2HyhkXqsHVzWg6nbzF5mdMNYpuLtjVNY4neMEm0_GoFkPRUehQ16I6CG6p639NTQ0mw-JlKDCx-7a3SlQcEg1F8jUy3WncBOxOxZefrxIshA)

```mermaid
flowchart TD
    I["Request and context"] --> P["Planning<br/>Gather evidence and propose work"]
    P --> F{"Final plan for this turn<br/>Tool work proposed?"}
    F -->|Yes| E["Execution<br/>Carry out eligible steps"]
    F -->|No| C["Reply and execution account"]
    E -->|Results or reason work paused or stopped| C

    click P "https://github.com/leonapivato/ai-assistant/wiki/Planning#the-map" "Open the planning map"
    click E "https://github.com/leonapivato/ai-assistant/wiki/Execution#the-map" "Open the execution map"
    click C "https://github.com/leonapivato/ai-assistant/wiki/Planning-and-execution#the-reply" "How the reply uses the result"
    style P fill:#dbeafe,stroke:#2563eb,color:#172554
    style E fill:#dcfce7,stroke:#16a34a,color:#14532d
```

Open the detailed maps: **[Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning#the-map)** · **[Execution](https://github.com/leonapivato/ai-assistant/wiki/Execution#the-map)**.

The boxes are connected phases coordinated inside the hub, not separate services. Planning can repeat while gathering evidence; execution can progress through eligible steps. Those loops are expanded on their respective pages.

## The handoff

Planning produces a proposal, including any steps described by capability and parameters. Execution receives that final plan through orchestration, chooses suitable tools, applies permissions, and records what happens. **The plan is neither authorization to act nor evidence that anything happened.**

The final plan is the plan used for this turn. Evidence gathered after its last revision remains available for the reply. A plan proposing no tool work can proceed to an answer or an explanation of what could not be done.

Execution results can reveal that a proposal is no longer suitable. Advancing through its remaining steps and returning to planning are different decisions. The intended workflow must preserve completed work, uncertainty, and authorization when work changes; the exact fallback and replanning rules remain under [design note #2202](https://github.com/leonapivato/ai-assistant/issues/2202) and the linked workflow requirements.

## The reply

The reply uses the available evidence and the execution account to explain the result. The account distinguishes successful, failed, uncertain, unattempted, and pending work. An approval pause presents the pending question; it need not have a composed answer.

The client shows the recorded execution account alongside any composed explanation. If the prose claims success and the record disagrees, the prose is wrong. A failure to compose an answer does not undo a successful action.

For example, a plan to book a campsite and add it to the calendar is a proposal for two pieces of work. If the booking succeeds and the calendar update fails, the user should receive those two facts, with the completed booking preserved.

## Explore deeper

| Page | What you’ll understand |
| --- | --- |
| [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) | How evidence shapes the proposal, what permits revision, and what passes to Execution. |
| [Execution](https://github.com/leonapivato/ai-assistant/wiki/Execution) | How each eligible step moves through selection, permission, execution, and assessment. |

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Request lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle) | How requests, questions, and outcomes cross between the client, hub, and capabilities. |

<details>
<summary>Sources and verification</summary>

Implementation and governing clauses inspected at [4e150836](https://github.com/leonapivato/ai-assistant/commit/4e150836f0a3b95352d36ce98bd41b123aecfef9), on 2026-09-10. This is a source review, not an end-to-end workflow test.

- **Proposal and handoff:** [ADR-0014](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0014-planning-model.md) §2 and [ADR-0228](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0228-a-serviced-read-may-revise-the-plan-once-and-the-turn-stops-looking-at-a-bound-or-a-deadline.md) §§2–5, including [ADR-0240](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0240-the-planner-asks-by-window-and-label-and-an-empty-structured-read-sends-it-back-to-plan.md) §6's revision condition and [ADR-0242](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0242-the-act-that-trusts-a-destination-has-its-own-surface-and-a-search-that-did-not-happen-is-explained-in-the-reply.md)'s search-not-serviced reporting supersession. Checked against [planner](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/planning/planner.py), [orchestration loop](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/loop.py), and [engine](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/engine.py).
- **Selected, permitted work:** [ADR-0037](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0037-joining-selection-permission-and-execution.md) §§2–4, [ADR-0144](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0144-selection-prefers-the-least-severe-capable-declaration-and-opens-no-question-of-its-own.md), and [ADR-0148](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0148-an-egress-call-is-authorised-as-one-whole-and-nothing-in-it-moves-after-the-ruling.md) with their recorded amendments and supersessions. Checked against [step runner](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/runner.py) and [executor](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/executor.py). Neither the planner's proposal nor its revision supplies authorization.
- **Trustworthy reporting:** [ADR-0170](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0170-a-reply-is-not-a-tool-the-turn-composes-its-answer-and-the-outcome-carries-it.md) §§5–6 and [ADR-0084](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0084-the-local-api-and-the-cli-as-a-client.md) §8, including their recorded supersessions. Checked against [reply composition](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/composing.py), [engine](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/engine.py), and [client rendering](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/interfaces/cli.py). The account is authoritative; instructions to the composing model are not a guarantee that its prose is correct.

The multi-step example follows the adopted direction in [#2171](https://github.com/leonapivato/ai-assistant/issues/2171), with recovery in [#2172](https://github.com/leonapivato/ai-assistant/issues/2172) and steering in [#2173](https://github.com/leonapivato/ai-assistant/issues/2173), checked live during this review. Their missing dependency, workflow-approval, continuation, and recovery contracts remain to be ratified. [ADR-0014](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0014-planning-model.md) §7 defers dependencies and output references; [ADR-0170](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0170-a-reply-is-not-a-tool-the-turn-composes-its-answer-and-the-outcome-carries-it.md) §5 and the inspected engine retain first-step driving. The detailed maps identify these boundaries without treating the diagrams as amendments to ADRs.

</details>
