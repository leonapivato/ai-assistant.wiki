[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Request lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle) → **Task lifecycle**

**How does the assistant carry an understood request through to a supported outcome?**

A task has six responsibilities: understand the request, investigate whether it is feasible, form a plan, validate and authorize it, execute eligible steps, and verify and report the outcome. They share a retained goal: what the user wants, what has been learned, and what has already happened.

A **goal** describes the outcome being sought. An **attempt** records a particular effort toward it, including its phase, progress and reason for stopping. A **turn** is one interaction with the user. An attempt can pause across turns, and a goal can have several attempts. Ending a turn or attempt does not by itself establish that the goal was achieved.

Phase 1 has two separate explanations for review: [Understanding the request](https://github.com/leonapivato/ai-assistant/wiki/Understanding-the-request) describes the current implementation; [Understanding the request — proposed design](https://github.com/leonapivato/ai-assistant/wiki/Understanding-the-request-proposed-design) develops a turn-centred flow using conversation and relevant memory, with deeper goal research in investigation.

The Phase 2 baseline is [Investigating the request](https://github.com/leonapivato/ai-assistant/wiki/Investigating-the-request): the current planner-and-read loop, its evidence records, stopping rules and implementation boundaries. Its relationship to the proposed Phase 1 is under review.

## The map

```mermaid
flowchart TD
    U["1. Understand<br/>Outcome and requirements"] --> I["2. Investigate<br/>Feasibility and evidence"]
    I --> P["3. Plan<br/>Actions and dependencies"]
    P --> A["4. Validate and authorize<br/>Validity and permission"]
    A --> E["5. Execute<br/>Eligible steps and recorded results"]
    E --> V["6. Verify and report<br/>What the evidence establishes"]
    G["Retained goal<br/>Understanding, evidence and effects"] --- U
    G --- P
    G --- V
    click U "https://github.com/leonapivato/ai-assistant/wiki/Understanding-the-request" "Read the current Phase 1 implementation and its link to the proposed design"
    click I "https://github.com/leonapivato/ai-assistant/wiki/Investigating-the-request" "Read the current Phase 2 investigation implementation"
```

The arrows show the main order of responsibilities. They do not require six model calls or six user interactions. A simple question can pass through responsibilities that require no additional work.

Later discoveries can require a new interpretation, further investigation, or another plan. Retained evidence and completed effects survive that reconsideration. The stored phase has a narrower meaning: within an attempt it moves forward only. Revising the understanding during investigation does not rewind that phase; a new attempt starts at Understand.

## What each phase must establish

| Phase | Question it answers | Handoff |
| --- | --- | --- |
| [Understand](https://github.com/leonapivato/ai-assistant/wiki/Understanding-the-request) | What does the user want, and what would count as done? | Outcome, constraints, conditions and success criteria; clarification where material ambiguity remains. |
| [Investigate](https://github.com/leonapivato/ai-assistant/wiki/Investigating-the-request) | Can those requirements be met? | Findings with sources and applicability, viable options, and unresolved facts or blockers. |
| Plan | Which actions should achieve the outcome? | Concrete parameters or result references, dependencies, conditions, permitted branches and verification criteria. |
| Validate and authorize | Is the plan valid, and does permission cover its actions? | A validated proposal with authorization coverage and any remaining execution conditions, or a reason to pause or revise. |
| Execute | Which steps are eligible now, and what happens when they run? | Recorded attempts, returned results, completed effects and uncertain outcomes. |
| Verify and report | What outcome does the record support? | Success, partial completion, a condition preventing action, failure or uncertainty, with an appropriate next step. |

Permission and evidence answer different questions. Permission to book does not establish dry weather. A dry forecast does not grant permission to book. Both must hold where the action requires them, and the checks must still apply when it is dispatched.

## The campsite example

“Reserve our usual campsite for next weekend, but only if it will be dry.”

Understanding establishes which campsite and dates the user means, relevant booking requirements, and what “dry” means for this request. Investigation determines the forecast, availability and terms. Planning connects booking to those findings as executable prerequisites. Validation and authorization establish that the proposed reservation matches the request and is covered by permission. Execution submits it only when eligible. Verification checks what the returned evidence establishes and reports that result.

If the campsite is unavailable, that finding does not erase an applicable forecast. If the dates change, the forecast must be reassessed. If a reservation might already exist after a timeout, that uncertainty remains part of the task; another booking is not an ordinary retry. The agreed recovery direction asks permission for the designated status check and carries an accepted check through the normal phases.

Corrections and clarification can arrive on subsequent turns. Live steering during a running turn and autonomous monitoring are separate extensions. After a completed booking, “make it Sunday” is a new request to modify a real result, with its own authorization coverage.

## Explore deeper

| Page | What you’ll understand |
| --- | --- |
| [Understanding the request](https://github.com/leonapivato/ai-assistant/wiki/Understanding-the-request) | Current implementation: association inputs, goal selection, interpretation and clarification. |
| [Understanding the request — proposed design](https://github.com/leonapivato/ai-assistant/wiki/Understanding-the-request-proposed-design) | Proposed flow: establish this turn's objective, retain concerns and clarify when needed; an ongoing goal is optional context. |
| [Investigating the request](https://github.com/leonapivato/ai-assistant/wiki/Investigating-the-request) | Current implementation: read selection, repeated rounds, evidence retention, stopping rules and gaps against the ADRs. |

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) | The planner, its supplied context and the evidence-reading loop. |
| [Execution](https://github.com/leonapivato/ai-assistant/wiki/Execution) | Tool selection, permission checks and carrying out proposed actions. |

<details>
<summary>Sources and verification</summary>

Prepared on 2026-09-17 against application revision [ec0a23d4](https://github.com/leonapivato/ai-assistant/commit/ec0a23d4e46b0578032460441dc09b2a1d0acab9), matching main when inspected. This overview explains the adopted design; it is not acceptance evidence for all six phases.

The owner's Phase 1 review on 2026-09-17 distinguishes the current turn's objective from an optional ongoing goal. The proposed direction uses conversation and relevant memory to understand this turn and places deeper goal research in investigation, without mandatory goal selection or a second goal-context resolution pass. These changes require explicit updates to existing contracts. The owner requested separate implementation and proposal pages; the proposed-design page records the direction and outstanding decisions, while the original page retains the implementation evidence.

- [#2255](https://github.com/leonapivato/ai-assistant/issues/2255) supplies the walkthrough and handoffs. Its later owner rulings cover between-turn sequencing, permission for timeout reconciliation, authorization ending with the request, simulated booking for the demonstration, and deferred stronger verification.
- [ADR-0249 §6](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/docs/adr/0249-the-goal-carries-its-interpretation-the-attempt-carries-the-phase-and-the-planner-returns-its-understanding.md) gives phases their forward-only stored meaning. The responsibility-level return arrows in #2255 are not a literal state-transition specification.
- [#1908](https://github.com/leonapivato/ai-assistant/issues/1908) preserves historical milestone acceptance. Under the [planning reset (#2518)](https://github.com/leonapivato/ai-assistant/issues/2518), it and the #2255 campaign are retired planning records, not current dispatch authority. Future delivery scope and acceptance live in [native GitHub Milestones](https://github.com/leonapivato/ai-assistant/milestones) and their linked acceptance issues. Components merged, an integration demonstrated and a milestone accepted remain different claims; retirement is not acceptance.
- [#2491](https://github.com/leonapivato/ai-assistant/issues/2491) records an unresolved cross-phase continuation case: an attempt left running at Verify with a pending step can raise on the next turn. Its latest recorded ruling treats supersession, attempt ending and reuse as one design question. A passing demonstration that omits this case does not establish general recovery.

The older Planning and Execution detail pages retain their own inspected revisions. Their detailed maps need review as the phase-by-phase documentation proceeds; they should not be used as evidence that the complete lifecycle has passed acceptance.

</details>
