[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Request lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle) → [Task lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Task-lifecycle) → **Understanding an activation — proposed design**

**Why has the assistant become active, and what should it attend to?**

An **activation** is an occasion for the assistant to consider new input in the context of the user's life and ongoing work. Phase 1 establishes what prompted it, why that matters, and what useful work should follow. User messages and proactive inputs enter the same understanding process.

## What can activate the assistant?

| Input | Example |
| --- | --- |
| A user message | “Help me prepare for tomorrow.” |
| An observed change | A connected calendar reports that tomorrow's meeting moved. |
| A scheduled check | It is time to review preparations under a standing instruction. |
| A result from ongoing work | A background comparison finishes, or a dependency becomes available. |

An activation is a bounded occasion to consider these inputs; ongoing work provides continuity across activations. One activation may affect several pieces of work. Conversation is relevant context when present, and the user need not be there for an activation to occur.

## The map

```mermaid
flowchart TD
    A["User message, observed change,<br/>scheduled check or internal result"] --> B["Assemble relevant context"]
    B --> C["Understand the activation<br/>What happened, why it matters,<br/>and what needs attention"]
    C -->|Useful work is clear| D["Hand understanding to investigation"]
    C -->|A decision or later condition is needed| E["Retain unresolved understanding<br/>Ask when appropriate, or defer"]
    C -->|Nothing further is useful| F["End without further work"]
    E -.->|A relevant new input arrives| A
```

These outcomes apply to the affected work: one unresolved point need not block unrelated progress. Becoming active does not require notifying the user. Asking a proactive question is itself a contact decision, subject to the user's notification preferences and permissions.

## What Phase 1 establishes

Assemble the input's source and timing, relevant memory, current circumstances, and any connected work or standing instructions. Include conversation where it helps. Keep observed facts, user instructions and the assistant's inferences distinguishable.

The resulting **activation understanding** captures:

- **Why now:** what arrived or changed, and why it may matter to the user.
- **Connection:** what existing work or standing interest it affects, or whether it suggests something new.
- **Useful outcome:** what to investigate or reconsider, with the applicable constraints.
- **Uncertainty and disposition:** what is missing, and whether to proceed, seek a user decision, defer, or stop.

A proactive input may reveal an opportunity without the user having requested an outcome. Ground that opportunity in relevant context and keep it a proposal. An event's contents supply information; they do not grant authority. Later phases establish facts, choose actions and check permission.

Missing world facts usually call for investigation. A missing user decision may call for clarification. Preserve relevant understanding while waiting; a later input can revise it. Repeated notice of the same unchanged event should not create duplicate work or repeated interruptions.

## Example: a meeting moves

A permitted calendar source reports that tomorrow's meeting moved earlier. Relevant context connects it to an unfinished preparation task and a standing instruction to help the user prepare.

Phase 1 identifies that the preparation timing may need reconsideration and passes that question to investigation. It has not yet established that there is a conflict or that a notification is worthwhile. If the change has already been handled, the activation can end quietly. The same work remains available when the user later asks, “Am I ready for tomorrow?”

## Still to decide

Which inputs warrant activation, how related inputs are combined, what is retained, and how deferred work becomes eligible again need further design. This fresh outline leaves model-call counts, storage schemas and scheduling mechanics open.

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Understanding the request](https://github.com/leonapivato/ai-assistant/wiki/Understanding-the-request) | The current Phase 1 implementation baseline. |
| [Investigating the request](https://github.com/leonapivato/ai-assistant/wiki/Investigating-the-request) | The current Phase 2 baseline to revisit at this handoff. |

<details>
<summary>Sources and verification</summary>

Fresh design outline following the owner's 2026-09-17 reset. [The earlier proposal discussion (#2517)](https://github.com/leonapivato/ai-assistant/issues/2517) records the previous request-and-turn design; its scope and acceptance list do not define this replacement. No implementation is scheduled by this page.

Application inspected at [cc5c6788](https://github.com/leonapivato/ai-assistant/commit/cc5c6788e67ba6faec9ad36fce0ec190d3efccf9) on 2026-09-17. [Engine association](https://github.com/leonapivato/ai-assistant/blob/cc5c6788e67ba6faec9ad36fce0ec190d3efccf9/src/ai_assistant/orchestration/engine.py#L10001) selects a goal for a turn; the [upcoming-event producer](https://github.com/leonapivato/ai-assistant/blob/cc5c6788e67ba6faec9ad36fce0ec190d3efccf9/src/ai_assistant/orchestration/upcoming.py#L351) separately offers notification candidates. These establish the baseline, not a shared activation process.

[VISION](https://github.com/leonapivato/ai-assistant/blob/cc5c6788e67ba6faec9ad36fce0ec190d3efccf9/VISION.md) supplies the direction: ongoing goals, standing context and useful proactivity. Contract reconciliation remains necessary: ADR-0249/0250 govern goal-owned interpretation and goal-first association; ADR-0250 §14 prohibits proactive contact about paused goals and outstanding questions. ADR-0130, as amended by ADR-0215, governs notification decisions and duplicate suppression; ADR-0132 restricts what the calendar producer may conclude. These [ADRs](https://github.com/leonapivato/ai-assistant/tree/cc5c6788e67ba6faec9ad36fce0ec190d3efccf9/docs/adr) remain binding until explicitly changed. This outline changes neither code nor those contracts.

</details>
