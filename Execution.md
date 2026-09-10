[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → **Execution**

**How does the hub carry out a plan's steps, and decide whether work can continue after each result?**

This page follows the **final plan for this turn from [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning#the-map)**. Orchestration first checks whether it contains steps. When it does, the hub coordinates tool selection, permission decisions, execution, and progress through the work. A plan with no steps proceeds to a reply without starting an execution.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJy1VsFuGzcQ_ZUBfZWi2rGTVihSCI5iG0XtwErtFNocRtxZLSEuyZJcK4Llfy-GXMkr-2agOq0ozrw3M2_e6lFIW5IYi0rbtazRR_j2uTAAAFfzQnxRBjU4jQYq6yHWKkBsvfl94UefvnjbwFeNxiizLMQPGA4_weVjIfgMpDURlQkQIrnwRyGectpLvrb9h8IWrvsn1zbfhGiBfpJsI23hJt8I7WLp0dUw_T4vxDT9qqwpxI_8O3-uHwsx1WqpFppSJvDUoGJuDP6MOpsX4i-MsgaJDhdKq7gBNCWgX7YNmRhSdTPSJCNYQ7CgECFaqw8AZyllvkYlSNR6CxfzQkyc0xtw5BsVgrIGfKspJ70laX2Z0DxhCQuUKyhJqvCynNm-Ka2KyDUxAeAhKCozJYmmVCVGrmrCwCFQCOC8XXp-QFMm1HVNsSYPa-tXHJRmo0xLB4gXCXGitV1TuYXpvBDnGlUDC6qsp1RgSpf7TxB2pb9qTU51S1UbONXkFUhYATrn7QPqLdzPC_EV20BJY7vzBPUnkcuqSxPlvjGNA7D7lPLvQB7QhDX5Ldwx95rkqut0sPqBUsJYE_g0BB6ZNZXyDb7S0l2_FV2OHLOF6ctrXZk8GonG2MiAbUMHdU_TctzOC9FJILRSUggDqFDp1md21kNrJHleHLBtlLY5nNFtStPLO8lMjU0DTk1qcMMSkMRsuxUjU-aH605WW7jhrnsKZJgwK3YnFzSbbgNZvCilbU3c08iI57ZxmiJx1SFa5xis29Z7GL5LfXHWR8A1qqjMsjfwm8Lkm1IruYIrKEQdowvj0WipYt0u3knbjDRZg049YLQjVEMMQYWIJo7WaqVGz74DhbhxZIBH67pTaNAVog9y-RaQieQWDDlrwrmvMQJmP2RVqNgJU6sQoSG-1gedvQX0m7V6mHcr6RIKcWnXfbNq2L2UWQ72lgWS1R4GWatoVtyDnAOw288-sYs3tXzvaEM05XA3zz1DBLlTBS8p7wypBwqAzyvXc8Vn2-szu38Ls_ODRd4NigXRsi0EopAdPvlDgHWt2FDr7kWhAjj2n_KQyt3_0aQDA_q3pZCXrDM2QDZanmXy-OS7yU1cfNWpm7fQu6WEOdSqIrmRml4QYx_whLKmkE6kVsTL372H40YTXEGltB4flbKS9HEQorcrGh8df8D3pziQVls_Pjo-PXt_UvbDbrqw6rg6q37bh304_Xj662IX9kt1_PEE-2HT7znOWEMvg_LX4VqVsR6fuJ-7gxJDjd7jZnwGZ2IgGvINqlKMH0WsqeH_OyVV2OoongYC22hnGyPFOPqWBqJ1_E79rHDpscmHT_8Bl1YbQQ)

```mermaid
flowchart TD
    I["Final plan for this turn<br/>From Planning"] --> H{"Plan contains steps?"}
    H -->|Yes| N
    H -->|No steps to execute| O
    subgraph EX["Execution"]
        N{"Eligible step remaining?"} -->|Yes| S["Match capability and arguments<br/>Select one best tool"]
        S -->|Selected call| G["Apply permission rules<br/>Record and read back decision"]
        S -->|No suitable tool or tied best candidates| A["Assess progress and<br/>whether work can continue"]
        G -->|Allowed| E["Claim before call<br/>Execute selected tool"]
        G -->|Refused| A
        G -->|Ask approval| W["Pause for approval<br/>Keep this step and call"]
        W -->|User answer| V["Check and resolve<br/>the recorded confirmation"]
        V -->|Allowed and recorded| E
        V -->|Refused or cannot resume| A
        E --> R["Record success, failure<br/>or uncertain outcome"]
        R --> A
        A -->|Another step may proceed| N
    end
    N -->|No| O["Present reply and<br/>any execution account"]
    A -->|Complete or stopped| O
    W -.->|Report awaiting approval| O

    click I "https://github.com/leonapivato/ai-assistant/wiki/Planning" "Open the planning map"
    click H "https://github.com/leonapivato/ai-assistant/wiki/Action-plan" "What a plan and its step list mean"
    click S "https://github.com/leonapivato/ai-assistant/wiki/Tool-selection" "How capability matching, argument checks, and ranking select a tool"
    click G "https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval" "How a complete call receives a recorded permission decision"
    click W "https://github.com/leonapivato/ai-assistant/wiki/Confirmation" "What the user sees and answers while the step is paused"
    click V "https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval" "How the recorded question and call are checked before resumption"
    click O "https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle" "How the reply reaches the client"
    style I fill:#dcfce7,stroke:#16a34a,color:#14532d
    style O fill:#f1f5f9,stroke:#64748b,color:#0f172a
    style EX fill:none,stroke:#64748b,stroke-width:2px,stroke-dasharray:5 5
```

**Input: [Planning → final plan](https://github.com/leonapivato/ai-assistant/wiki/Planning#what-passes-to-execution). Output: [the reply and execution account](https://github.com/leonapivato/ai-assistant/wiki/Execution#the-reply).**

Read downward. The initial decision belongs to orchestration and sits outside the execution box. A zero-step plan reaches the reply without entering that box. The long return arrow advances through **different eligible steps of the existing plan**. The approval path resumes the **same step and selected call**. The dotted arrow reports a pause while the hub awaits the user's answer; it does not mark the step complete.

The outer loop expresses the adopted dependent-workflow direction in [#2171](https://github.com/leonapivato/ai-assistant/issues/2171), with recovery and steering in [#2172](https://github.com/leonapivato/ai-assistant/issues/2172) and [#2173](https://github.com/leonapivato/ai-assistant/issues/2173). Exact dependency, failure-continuation, and workflow-approval contracts remain to be ratified. The per-step path does not settle those wider choices.

## How it works

**No steps means no execution is started.** The hub still saves the plan and its reason, then composes a reply from the available evidence. It creates no step outcome. The reason matters: answering directly is different from being unable to perform a requested act. Neither the empty plan nor the absence of an error proves the user's goal was achieved.

**Eligibility comes before another step runs.** A remaining step must have the prerequisites needed to proceed. Completing an attempt is not enough: a step that requires a confirmed reservation cannot use an uncertain booking as its input. The return arrow preserves earlier results instead of starting the plan again.

**Selection chooses one tool for the step.** [Tool selection](https://github.com/leonapivato/ai-assistant/wiki/Tool-selection) opens the matching, argument checks, and ranking process. One eligible candidate must rank ahead of all others; a tie leaves no selection. This chooses how to perform a step, not which workflow step should happen next.

**Permission applies to the selected call.** [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) opens the immediate ruling and later-answer paths. A rule can allow the call, require approval, or refuse it. The hub acts from the recorded decision, with disclosure authorization covering the destination and payload as well as the operation.

**Approval preserves the pending work.** The hub retains the step, selected tool, and recorded question while waiting. A [confirmation](https://github.com/leonapivato/ai-assistant/wiki/Confirmation) presents that work to the user. A later answer must resolve the same question under the resume checks. Approval cannot silently be reused after the proposed call changes, and refusal does not select the next candidate.

**Execution records what happened.** The hub records a claim before invoking the selected tool, then records its outcome. Success, failure, and uncertainty remain distinct. Tool acceptance supports only what that integration actually confirmed; it may not establish that the user's intended real-world outcome occurred.

## What happens after a result?

The assessment asks whether the remaining work may proceed given what actually happened. It does not automatically advance to the next numbered step.

A confirmed result can satisfy another step's prerequisite. A failure may prevent dependent work while leaving an independent step potentially useful; whether to continue requires the workflow's continuation rules. An uncertain external effect needs reconciliation or an explicitly unresolved state. Cancellation must prevent later actions after it is acknowledged, while completed or uncertain effects remain in the account.

Continuing, retrying, and replanning are different decisions. The loop shown here continues within the existing plan. A permitted retry repeats the selected call under execution's safety and attempt limits. A replacement plan changes the proposed work and must preserve earlier outcomes and applicable authorization. [Design note #2202](https://github.com/leonapivato/ai-assistant/issues/2202) explores that fallback boundary; this map does not add an automatic return to the planner.

## The reply

The reply uses the available evidence, the plan's reason, and any execution account to explain what happened. Where steps were considered, the account distinguishes successful, failed, uncertain, unattempted, and pending work. An approval pause presents the pending question; it need not have a composed answer.

The client shows the recorded execution account alongside any composed explanation. If the prose claims success and the record disagrees, the prose is wrong. A failure to compose an answer does not undo a successful action. A zero-step plan has no execution account to invent; its reply explains the answer or the reason the requested work could not be performed.

## Example

The [planning example](https://github.com/leonapivato/ai-assistant/wiki/Planning#example) shows how a stored campsite identifier reaches a proposed booking. If the user also asks to add the confirmed booking to their calendar, the plan includes dependent work.

Execution considers the booking step, selects a suitable tool, and obtains any required approval. After the call, the hub assesses the recorded result:

- **Confirmed reservation:** the calendar step can use the booking details, with its own selection and permission checks.
- **Booking failed:** the plan has no confirmed reservation to put on the calendar. Choosing another campsite requires a replacement proposal.
- **Outcome unknown:** the booking may have happened. The hub cannot safely infer either a reservation or permission to try the booking again.

If booking succeeds but the calendar step fails, the account must preserve both facts: the campsite is booked, but the calendar was not updated. The reply cannot call the whole workflow complete.

## Explore deeper

| Page | What you’ll understand |
| --- | --- |
| [Tool selection](https://github.com/leonapivato/ai-assistant/wiki/Tool-selection) | How a step's capability and arguments lead to one eligible tool, or a reported selection problem. |
| [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) | How a selected call is allowed, refused, or paused, and how a valid answer resumes it. |

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) | Where the proposed steps come from and when evidence can revise them. |
| [Request lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle) | How approval requests and outcomes reach the user through the client. |

<details>
<summary>Sources and verification</summary>

Implementation and governing clauses inspected at [4e150836](https://github.com/leonapivato/ai-assistant/commit/4e150836f0a3b95352d36ce98bd41b123aecfef9), on 2026-09-10. This is a source review, not an end-to-end workflow test.

The outer loop illustrates the adopted requirements in [#2171](https://github.com/leonapivato/ai-assistant/issues/2171), [#2172](https://github.com/leonapivato/ai-assistant/issues/2172), and [#2173](https://github.com/leonapivato/ai-assistant/issues/2173), checked live during this review. [ADR-0014](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0014-planning-model.md) §7 defers dependency and output-reference design. [ADR-0170](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0170-a-reply-is-not-a-tool-the-turn-composes-its-answer-and-the-outcome-carries-it.md) §5 retains the first-step limit until plan driving lands; the inspected [engine](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/engine.py) drives at most `turn.plan.steps[0]`. The diagram is not evidence that the missing multi-step contracts are ratified. ADR-0170's parenthetical issue #242 resolves to unrelated confirmation-recovery work, not the workflow tracker.

- **Zero-step path:** [ADR-0176](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0176-a-planner-may-decline-to-name-a-capability-and-the-decline-is-asserted-rather-than-empty.md) §6, with [ADR-0211](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0211-the-planner-is-told-which-capabilities-exist-and-an-act-nothing-advertises-is-declined.md) §§4–7's two grounds for proposing no steps. Checked against the [engine's empty-plan branch](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/engine.py). The goal and every plan produced are saved, the reply is composed with no step outcome, no execution is started, and no step-execution capacity slot is taken. The initial diamond explains that orchestration branch outside the execution box.
- **Plans and handoff:** [ADR-0014](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0014-planning-model.md) §§2–4 and [ADR-0228](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0228-a-serviced-read-may-revise-the-plan-once-and-the-turn-stops-looking-at-a-bound-or-a-deadline.md) §5. Checked against [planner](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/planning/planner.py), [orchestration loop](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/loop.py), and [engine](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/engine.py). Execution state is distinct from the immutable proposal.
- **Selection:** [ADR-0037](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0037-joining-selection-permission-and-execution.md) §1, as superseded by [ADR-0144](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0144-selection-prefers-the-least-severe-capable-declaration-and-opens-no-question-of-its-own.md) §§1, 5–6 and supplemented by [ADR-0145](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0145-arguments-are-checked-before-anyone-is-asked-and-one-dialect-is-read.md)'s argument validation. Checked against [selection](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/selection.py) and [step runner](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/runner.py). A tie or invalid arguments can leave the step pending without a committed decision; “assess progress” does not imply recording a skipped step for every selection failure. Once a choice and its permission decision are recorded, the step does not switch to another candidate.
- **Permission and approval:** [ADR-0037](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0037-joining-selection-permission-and-execution.md) §§2–5, including [ADR-0041](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0041-a-refusal-is-recorded-in-one-transition.md)'s direct-denial transition, and [ADR-0148](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0148-an-egress-call-is-authorised-as-one-whole-and-nothing-in-it-moves-after-the-ruling.md) with its recorded supersessions in [ADR-0192](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0192-an-authorisation-is-spent-by-the-act-it-authorises-and-the-trail-gains-an-invocation-row.md) and [ADR-0231](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0231-the-planner-asks-for-a-search-the-turns-own-words-compose-it-and-the-results-come-back-as-records.md). Checked against [step runner](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/runner.py). The map expands decide → record → read back → claim and distinguishes `run` from `resume`, which checks and resolves the recorded confirmation. The approval arrow covers both refusal and inability to resume; these can leave different durable states.
- **Execution and recovery:** [ADR-0014](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0014-planning-model.md) §4, [ADR-0029](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0029-the-tool-invocation-contract.md), and [ADR-0192](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0192-an-authorisation-is-spent-by-the-act-it-authorises-and-the-trail-gains-an-invocation-row.md). Checked against [executor](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/executor.py) and [engine recovery](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/engine.py). Automatic retry requires a retryable failure, safe repetition, and the governing attempt limits. An indeterminate outcome is never automatically retried. The workflow loop does not change those rules.
- **Reporting:** [ADR-0170](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0170-a-reply-is-not-a-tool-the-turn-composes-its-answer-and-the-outcome-carries-it.md) §§5–6, with its streaming and routed-outcome supersessions, and [ADR-0084](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0084-the-local-api-and-the-cli-as-a-client.md) §8. Checked against [reply composition](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/composing.py), [engine](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/engine.py), and [client rendering](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/interfaces/cli.py). The execution account accompanies any composed answer; an approval pause can present its confirmation without a composed reply. Reporting a pause is not recording completion.

The campsite example illustrates dependency and partial completion under the adopted workflow requirements; it specifies no booking integration. Value transfer, failure continuation, workflow approval, durable recovery, and cancellation transitions remain the contract work identified in #2171–#2173. [Design note #2202](https://github.com/leonapivato/ai-assistant/issues/2202) contributes fallback questions.

</details>
