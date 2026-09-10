[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → **Planning and execution**

**How does the hub turn a proposed plan into permitted work and a trustworthy account of the result?**

The **planner** proposes what to do using the request, available context, and information supplied to it. **Orchestration** is the code that coordinates the work: it calls the planner, services requests for information, takes action steps through selection and permissions, and arranges the reply. The planner's proposal is neither authorization to act nor evidence that anything happened.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJxdUk2P0zAQ_Ssj98ClBbFQkCK00qpbVVxQ1CL1kOzBtSfUwvFkx-N2q83-dxSHfsDVfh_z5s2rMmRRFarxdDR7zQI_H-sAAPC9qtUanxNGAR0sGAqCL1KrJ5jN7qGsalV6HQLytx1_uC-ZOooIGjqvQ62eRpVyAPdnHRca4laLo9DDuqrVBvngDEKH3DoRtMCobbzQ1zB7n_kHFx2FYQjrBnqEFqWH8tblwQw_EAU7EALL7oA9bLKNRyOgISYneucRhMhfXDaZPoLQgtHe97CqavXQdf40DhezPyeP1-lWo23XMR20h4Bo0fawrWq11U6gIQbZI6SI_C6CRZNTXPjbkR_iEXmYeMAyGmKbF5F31sPqHzPv6Yg2N3KG9rCsarV8QZMEb36Akhhq8eK3zM0tqlotqM1tMQ4Bj072ucSLOWaxIbE2hlKQ_zKvsUlxcF7cbvAHXRdMDCm454Rg9uQMXqDlGarHurrxcK5a6zHoQTuflfDgLIa_CiMkyskjlNA474uJ3aFucBqF6TcWk7v5l0-4mxryxMXk49e7-fyzmqoWudXOquJVyR7b4egtNjp5UW9TpZPQ5hSMKoQTTlXqrBZ8dPoX63Z8fPsDq_gPtw)

```mermaid
flowchart TD
    I["Request and context"] --> P["Planner<br/>Propose a plan"]
    P -->|Request information| R["Service permitted reads"]
    R -.->|Revision conditions met| P
    P -->|Action step to drive| S["Select a suitable tool"]
    S -->|Selected call| G["Apply permission rules"]
    G -->|Approval needed| W["Wait for the user's decision"]
    W -->|Answer to the recorded request| G
    G -->|Allowed and recorded| E["Execute and record outcome"]
    E --> C["Compose reply with<br/>recorded execution account"]
    G -->|Refused| C
    S -->|No suitable or unique choice| C
    P -->|No action proposed| C
    R -->|Available evidence| C

    style P fill:#dbeafe,stroke:#2563eb,color:#172554
```

The boxes show stages coordinated inside the hub, not separate services. Arrows show what a stage supplies or hands off; they do not mean every branch runs. The action branch uses the final plan after information gathering; the read branch also supplies evidence for the reply. Each read follows its own access and disclosure rules even though it is drawn separately from the action's permission check.

The dotted return is a **bounded planning revision after a read**. The approval return resolves a recorded permission request. Neither is an instruction to keep acting until the model decides it is finished. There is deliberately no automatic arrow from execution back to the planner.

## How it works

**The planner proposes; it does not operate tools.** It describes steps in terms of capabilities—what needs doing—rather than choosing an implementation to invoke. It may instead propose no action, because the request can be answered from available information or no advertised capability can perform the requested act. Those two reasons should lead to different explanations to the user.

**More information can change the proposal.** The planner may ask for a supported read. Orchestration services it under the applicable rules and, when the revision conditions hold, calls the planner again with the resulting information. A revision is a new plan; it does not overwrite the earlier decision. The hub enforces the limits on this process. A failed read does not give the planner permission to try indefinitely, and useful information may still reach the reply even when no further revision is allowed.

**A missing detail and missing permission are different problems.** “How far are you willing to travel?” clarifies the goal and can be answered in a later conversational turn. “May I make this booking?” concerns a particular action. The approval path in the diagram is for the latter; the hub keeps the pending decision tied to the call it concerns. An answer about travel distance cannot substitute for booking approval.

**Selection finds a tool; permissions determine whether it may run.** A capability name alone is insufficient. The hub needs a suitable tool and valid arguments, and it must resolve the applicable permission decision before execution. A rule may allow the call without another prompt, require the user's approval, or refuse it. For a call that discloses information, authorization also covers the destination and payload. Changing the proposed call cannot silently reuse permission for the old one.

**Execution establishes what happened.** The hub records a claim before invoking the tool, then records the outcome. Successful, failed, and indeterminate outcomes are different facts. If an interrupted action may have taken effect, the hub must preserve that uncertainty rather than automatically retrying and risking a duplicate action. Retry and recovery rules belong to deterministic execution code, not model judgment.

**The reply explains the record.** The composing stage receives the available evidence and an account of actions, including steps that were not driven. The client displays the execution account alongside the prose. A fluent answer cannot turn an unexecuted plan into a completed action, and a failure to compose an answer does not undo a successful action.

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

Implementation inspected at [b9bac0a7](https://github.com/leonapivato/ai-assistant/commit/b9bac0a79c34dd43609cab087e3e5053ea6fd295), on 2026-09-10 (UTC). This is a source review, not an end-to-end booking test.

The map separates the read/revision path from driving an action step. [ADR-0228](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0228-a-serviced-read-may-revise-the-plan-once-and-the-turn-stops-looking-at-a-bound-or-a-deadline.md) §§2–4 permits at most two planner calls per turn and gates revision by the operation's planning budget; [ADR-0240](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0240-the-planner-asks-by-window-and-label-and-an-empty-structured-read-sends-it-back-to-plan.md) §6 expands the empty-structured-read condition without raising that bound. The inspected engine drives at most the first action step of the final plan. Multi-step plan driving, dependencies, and cancellation are tracked in [#242](https://github.com/leonapivato/ai-assistant/issues/242); no execution-to-planner loop is inferred from the read loop. A broader action-driven replanning mechanism needs its own governing decision.

Planner reads have their own rules. [ADR-0226](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0226-the-planner-names-one-more-read-beside-its-plan-and-the-loop-services-it-into-the-supply.md) and [ADR-0231](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0231-the-planner-asks-for-a-search-the-turns-own-words-compose-it-and-the-results-come-back-as-records.md) distinguish read requests from action steps; the web-search send still needs recorded authorization. The search servicer does not park for approval. The later authorization and reporting changes in [ADR-0235](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0235-the-establishing-act-rides-an-answer-to-a-confirmation-live-or-recorded-and-a-refused-search-reaches-the-user-as-history-and-not-as-work.md), [ADR-0238](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0238-a-destination-the-user-chose-may-be-told-what-the-turn-knows-and-the-searching-that-follows-runs-under-a-per-conversation-budget.md), [ADR-0241](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0241-the-search-seam-is-handed-the-deadline-it-runs-under-and-an-expiry-is-an-outcome-of-its-own.md) and [ADR-0242](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0242-the-act-that-trusts-a-destination-has-its-own-surface-and-a-search-that-did-not-happen-is-explained-in-the-reply.md) do not turn it into the action-confirmation path shown here.

- **Proposal:** [ADR-0014](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0014-planning-model.md) §§2–4 and [ADR-0047](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0047-the-model-backed-planner.md), read with [ADR-0176](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0176-a-planner-may-decline-to-name-a-capability-and-the-decline-is-asserted-rather-than-empty.md) and [ADR-0211](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0211-the-planner-is-told-which-capabilities-exist-and-an-act-nothing-advertises-is-declined.md). Checked against [planner](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/src/ai_assistant/planning/planner.py).
- **Read and revision:** [ADR-0228](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0228-a-serviced-read-may-revise-the-plan-once-and-the-turn-stops-looking-at-a-bound-or-a-deadline.md) and [ADR-0240](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0240-the-planner-asks-by-window-and-label-and-an-empty-structured-read-sends-it-back-to-plan.md), checked against [orchestration loop](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/src/ai_assistant/orchestration/loop.py) and [read servicing](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/src/ai_assistant/orchestration/reads.py).
- **Selection and permission:** [ADR-0037](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0037-joining-selection-permission-and-execution.md) §§2–4, its selection supersession [ADR-0144](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0144-selection-prefers-the-least-severe-capable-declaration-and-opens-no-question-of-its-own.md), argument validation in [ADR-0145](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0145-arguments-are-checked-before-anyone-is-asked-and-one-dialect-is-read.md), and whole-call binding in [ADR-0148](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0148-an-egress-call-is-authorised-as-one-whole-and-nothing-in-it-moves-after-the-ruling.md). Checked against [step runner](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/src/ai_assistant/orchestration/runner.py).
- **Execution and uncertainty:** [ADR-0014](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0014-planning-model.md) §4, [ADR-0029](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0029-the-tool-invocation-contract.md) and its invocation-ledger supersession [ADR-0192](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0192-an-authorisation-is-spent-by-the-act-it-authorises-and-the-trail-gains-an-invocation-row.md). Checked against [executor](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/src/ai_assistant/orchestration/executor.py) and [engine](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/src/ai_assistant/orchestration/engine.py).
- **Reporting:** [ADR-0170](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0170-a-reply-is-not-a-tool-the-turn-composes-its-answer-and-the-outcome-carries-it.md) §§5–6 and [ADR-0084](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0084-the-local-api-and-the-cli-as-a-client.md) §8. Checked against [reply composition](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/src/ai_assistant/orchestration/composing.py) and [client rendering](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/src/ai_assistant/interfaces/cli.py). The recorded step account remains authoritative under the streaming and routed-outcome supersessions noted in ADR-0170.

The outing illustrates these responsibilities without specifying a booking provider or implying that a proposed integration exists. Uncertainty concerns what the recorded execution evidence establishes, not a guarantee that model-written prose is accurate.

</details>
