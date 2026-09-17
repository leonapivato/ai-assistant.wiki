[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) → **Plan revision**

**When does read evidence permit another planning pass, and what happens when revision stops?**

Orchestration makes this decision after read servicing. It uses the read outcome and the operation's limits. The model is not asked to judge whether its own revision allowance has been exhausted.

## The map

For current iteration and stopping behavior, use [Investigating the request](https://github.com/leonapivato/ai-assistant/wiki/Investigating-the-request). This page's at-most-one-revision description reflects the earlier design; ADR-0251 replaced it with bounded rounds and attempt-level effort accounting.

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJydk0FrGzEQhf_KoFztLontBJaSUuJCSyCYtAQXbw5jadY7WCttpZHdkOS_l9U2S9LechXz3vfeSHpU2htSpaqtP-oGg8CPZeUAAL5tKnWVQiAn0Fl0H7ehuERnIFI4sCYzDYQGfBLtW6rUPUynl7B8rNRnayHQgSN7B9o7w8LexWwQUTjWTOZTpZ4H0LIXPv2k-AR3m0rdUh0oNoDmQEE4kgGNHW7ZsjDFMYZGa0EayuEcBcAdsqvU_eB6l-OsNpW6oWOegUCdRU0xq_S_1a6JusEvkCFNMfoAlt1-tFxly9ucUVJwIB5WPZzdLlscWZpskduTgS74zke0o8XQ9cY_wfWmUiPyvzB9QdQ6tcmikAE6sCGnaTS6zlnW_R15J-wS9Wm-_Cad-mXnuWFSW9Z7uINKNSJdLItix9Kk7Qft28KSd9jxAcUXyFOMkaOgk-LIey76ctMdOQo4mEKlvvojoPPSUBjrAUf4O0amUq-5t-_l9kvNwKuG9P7tVvvLrH0AhPwEA_1KFOUteP0e8Kv99VXRGUsZXbNDm8EvlCgPlmAFNVtbnpgtYU2TKMHvqTw5W5zPaDvR3vpQnpxenC0W89ey9YtM15ouRtnpOc7mOMrmi9mZURPVUmiRjSoflTTU9t_VUI3JinqeKEzivz84rUoJiSYqdQaFloy7gO1w-PwHPwpWPw)

```mermaid
flowchart TD
    I["Current plan<br/>and serviced-read outcome"] --> D{"All revision conditions<br/>satisfied?"}
    D -->|Yes| V["Refresh advertised capabilities<br/>and call the planner again"]
    V --> P["New plan replaces the current plan<br/>Keep the predecessor link"]
    P --> R["Return to Planning<br/>with the revised proposal"]
    D -->|No| K["Keep the current plan<br/>and accumulated evidence"]
    K --> X["Continue to Execution"]

    click V "https://github.com/leonapivato/ai-assistant/wiki/Plan-generation" "How another proposal is generated"
    click R "https://github.com/leonapivato/ai-assistant/wiki/Planning" "Check the revised plan for a read request"
    click X "https://github.com/leonapivato/ai-assistant/wiki/Execution" "Handle the final plan"
    style P fill:#dbeafe,stroke:#2563eb,color:#172554
    style X fill:#dcfce7,stroke:#16a34a,color:#14532d
```

The diamond groups conditions that must all hold. Its position is after servicing; the map does not prescribe the order used to report a stopping reason. A revised proposal returns to Planning's read-request decision.

## What permits another pass?

All of these conditions must hold:

- The operation declares a planning budget and permits read servicing.
- The current plan requested a read, and its servicing completed successfully.
- The servicing contributed a record not already supplied, or completed a structured read that returned no records at all.
- Fewer than two planner calls have occurred, and elapsed time remains below the operation's planning budget.

The governing bound is **two planner calls per turn: the initial proposal and at most one revision**. A revised plan's read can still be serviced, but it cannot trigger a third planning pass.

The time check occurs immediately before starting another planner call. It does not cancel a call already running. On a permitted revision, the hub refreshes capability names and supplies the accumulated evidence. The new plan has its own identity and a `supersedes` reference to its predecessor; the engine saves the plans before starting execution.

## Which empty or failed reads count?

A qualifying [empty-read fact](https://github.com/leonapivato/ai-assistant/wiki/Empty-read-facts) establishes that its particular structured read returned no records. The next planner call receives that ask unchanged, so it can reason about the result. The definition lists the exact qualifying conditions and shows an example.

Failed or partial servicing does not qualify. Neither does a read whose returned records were all duplicates, a read skipped because its allowance was exhausted, or an empty web search. These outcomes must not be treated as interchangeable evidence of absence.

## What happens when revision stops?

The hub uses the current plan for the handoff. Newly gathered evidence remains available for the reply even if no further planning pass can use it. Stopping does not certify that the plan is complete, executable, or sufficient to achieve the user's goal.

A second planner call that fails to produce a plan is a planning failure; it is not the normal “keep current plan” branch. [Plan generation](https://github.com/leonapivato/ai-assistant/wiki/Plan-generation) explains response repair and errors.

This loop revises a proposal before execution. Replanning after a tool failure remains a separate question in [design note #2202](https://github.com/leonapivato/ai-assistant/issues/2202).

## Example

The [campsite read](https://github.com/leonapivato/ai-assistant/wiki/Planning#example) returns a previously unseen reservation containing `PR-07`. With a revision available and time remaining, the hub requests another proposal that can include that identifier. If the time budget has already expired, it keeps the first plan; the evidence can still inform the reply, and Execution must handle the proposal's incomplete arguments.

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Plan generation](https://github.com/leonapivato/ai-assistant/wiki/Plan-generation) | What one planner call produces and how malformed output is handled. |
| [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) | Where the evidence and completion facts come from. |
| [Execution](https://github.com/leonapivato/ai-assistant/wiki/Execution) | What happens after the final plan is chosen. |

<details>
<summary>Sources and verification</summary>

Implementation and governing clauses inspected at [4e150836](https://github.com/leonapivato/ai-assistant/commit/4e150836f0a3b95352d36ce98bd41b123aecfef9), on 2026-09-10. This is a source review, not an end-to-end workflow test.

- **Conditions and limits:** [ADR-0228](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0228-a-serviced-read-may-revise-the-plan-once-and-the-turn-stops-looking-at-a-bound-or-a-deadline.md) §§2–4, partially superseded by [ADR-0240](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0240-the-planner-asks-by-window-and-label-and-an-empty-structured-read-sends-it-back-to-plan.md) §6 for completed empty structured reads and §7 for their planner input. Checked against [LearningLoop.respond, _stop_reason, and _planned](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/loop.py). The bound is two calls to Planner.plan, distinct from model-response repair attempts inside one call.
- **Operation budgets:** ADR-0228 §4 declares a 20-second planning-start budget, measured from loop entry, for converse and converse_streaming. Converse_spoken declares no revision budget and does not service these reads. The code requires elapsed time strictly below the budget.
- **History and handoff:** ADR-0228 §5, [_stamped](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/loop.py), and [plan persistence and execution handoff](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/engine.py). Orchestration stamps the predecessor; the model does not supply it. The prior plan remains in the stored chain.
- **Reporting:** ADR-0228 §10 with [ADR-0242](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0242-the-act-that-trusts-a-destination-has-its-own-surface-and-a-search-that-did-not-happen-is-explained-in-the-reply.md)'s limited reporting supersession. Stop and read facts reach reply composition as recorded data. This page does not add fallback execution or recovery from a failed planner call.

</details>
