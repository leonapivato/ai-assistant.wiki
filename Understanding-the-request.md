[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Request lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle) → [Task lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Task-lifecycle) → **Understanding the request**

**What must the assistant understand before it can pursue the right outcome?**

Understanding establishes what the user wants, the requirements that govern it, and what would count as success. It uses the user's words, relevant conversation, remembered preferences and necessary lookups. The result is a retained **interpretation** of a goal that can be revised as the conversation develops.

Two questions are distinct: which task a message belongs to, and what that task now means. “Actually, make it Sunday” needs both answers.

## The map

```mermaid
flowchart TD
    M["User message"] --> T{"Which task?"}
    T -->|Established task| G["Load retained understanding"]
    T -->|New request| N["Open a goal"]
    T -->|Unclear association| Q["Ask which task"]
    G --> U["Interpret with conversation<br/>and relevant evidence"]
    N --> U
    U --> R["Record outcome, requirements<br/>and their grounds"]
    R --> A{"Reported ambiguity<br/>is material?"}
    A -->|Yes| C["Ask one durable question<br/>Pause before executing steps"]
    C -.->|Answer in a later turn| G
    A -->|No| H["Continue with this understanding<br/>Investigate unknown world facts"]
```

This is a map of responsibilities, not separate model calls or a literal phase clock. Interpretation and a proposed plan can come from the same call. A read can resolve meaning during the investigation loop; the updated interpretation then accompanies subsequent planning.

## Identify the task

An explicit reference to an existing goal or its clarification question identifies the task directly. Otherwise, the assistant considers a bounded set of candidate goals associated with the conversation and judges whether the message continues one, explicitly names one, or starts something new. With no candidates it opens a goal without an association call.

If association remains unclear, it asks which task the user means before planning. It does not revise either candidate. That question is distinct from a clarification attached to a known goal. Resuming a retained goal from another conversation requires an explicit reference; relevant memory can still be retrieved across conversations without automatically associating the two tasks.

## Record the meaning

| Part of the interpretation | Meaning | Campsite example |
| --- | --- | --- |
| Outcome | The result being sought. | A reservation at the intended campsite for the intended stay. |
| Constraints | Bounds on an acceptable way to achieve it. | An established spending limit and party requirements. |
| Conditions | What must hold for the action to be appropriate. | Book only if the agreed dry-weather condition holds. |
| Success criteria | What evidence would establish completion. | A confirmed reservation matching the requested stay and requirements. |

Each recorded element also says where it came from. **User-stated** information points to words in the request; **from evidence** points to an available record; **inferred** identifies an interpretation the assistant made. These are grounds for the interpretation, not permission to act or proof that the proposed action will succeed.

Code checks that a claimed user span occurs in the message and that an evidence reference resolves. The model still judges whether those words or that record support the proposed meaning. A resolved reference alone does not mechanically prove that judgment correct.

The original message remains distinct from the evolving interpretation. The goal begins with the request as its initial outcome, and the planner can then propose a fuller understanding. Changes append a revision. Retaining an unchanged element preserves its grounds; a revised interpretation must explicitly keep or replace each element it still needs. Omitting an element removes it from the current interpretation, so preserving a budget when only the date changed is an important behavior to evaluate.

## Clarify material ambiguity

The model raises a question when the available context has not resolved meaning. Code then checks the question's subject. Ambiguity about the outcome, a success criterion or a condition is material. A constraint is also material when the same proposal includes a capability declared to have side effects. An inferred value does not automatically require a question.

At most one qualifying question from a call is taken. It is stored against the goal, the attempt waits for clarification, and no step of that turn's plan executes. Answering the question returns to the same goal. A late answer calls for a brief restatement and renewed consideration of evidence and authority; question expiry alone does not mean the user abandoned the request.

The absence of a question means the model reported no qualifying ambiguity. It does not establish authorization or satisfy a booking prerequisite. Those checks belong to later responsibilities.

## The campsite boundary

For “Reserve our usual campsite for next weekend, but only if it will be dry,” the key distinction is meaning versus the state of the world:

| Question | Responsibility |
| --- | --- |
| Which campsite does “usual” mean? | Understand, using relevant history or clarification. |
| Which stay dates does “next weekend” mean? | Understand, using the conversation and time context. |
| What weather would satisfy this user's “dry” condition? | Understand; resolve ambiguity if it changes whether to book. |
| Does the forecast meet that condition? | Investigate feasibility. |
| Is an acceptable reservation available? | Investigate feasibility. |

If history clearly identifies one campsite, it can establish the reference. If two remain plausible, ask which one. Neither a numerical weather threshold nor a spending limit should be presented as user-stated unless the user actually supplied it. These examples select no real campsite, dates or amounts.

The handoff is: “I know which reservation you want and the conditions under which you want it. I still need to establish whether those conditions can be met.”

## Revise without losing the task

If investigation finds the campsite closed, selecting a replacement may reopen the meaning of the request. The revised understanding keeps unaffected requirements and retained findings. Whether an earlier forecast applies to a replacement campsite is a separate evidence question; keeping it does not make it usable automatically.

Before completion, a date correction may revise the existing task. After a confirmed reservation completes it, a date change is a new request concerning the completed booking. Likewise, “stop working on this” and “cancel the booking” mean different things: the latter requests another action. Ask when that distinction is unclear, particularly if an earlier booking may already exist.

<details>
<summary>Sources and verification</summary>

Application revision inspected: [ec0a23d4](https://github.com/leonapivato/ai-assistant/commit/ec0a23d4e46b0578032460441dc09b2a1d0acab9), 2026-09-17. This review checks the implementation mechanisms and existing controlled tests. It does not establish the current live model's reliability on every understanding scenario.

| Requirement checked | Implementation evidence |
| --- | --- |
| Retained interpretation, grounds and element retention | [Interpretation resolution](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/orchestration/interpretation.py#L627), governed by ADR-0249 §7 and its amendments. |
| Updated understanding reaches subsequent planning; plans target the resulting revision | [Learning loop](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/orchestration/loop.py#L2550) and [turn tests](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/tests/orchestration/test_loop_understanding.py). |
| Association, questions, unrelated turns, restart and late answers | [Goal association tests](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/tests/orchestration/test_engine_goal_association.py). |
| Materiality comes from subject kind and capability declarations | [Question selection](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/orchestration/goals.py#L812) and [registry check](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/orchestration/loop.py#L3730). |
| Revision and resumption announcements | [Announcement tests](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/tests/orchestration/test_engine_goal_announcement.py). |

Ran `pytest -q` over `tests/orchestration/test_interpretation.py`, `test_loop_understanding.py`, `test_engine_goal_association.py`, `test_engine_goal_record.py` and `test_engine_goal_announcement.py`: **103 passed**. These tests exercise controlled planner output, not live semantic judgment.

The governing decisions are [ADR-0249](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/docs/adr/0249-the-goal-carries-its-interpretation-the-attempt-carries-the-phase-and-the-planner-returns-its-understanding.md) §§1, 6–9 and [ADR-0250](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/docs/adr/0250-a-turn-finds-its-goal-before-it-plans-and-a-material-ambiguity-becomes-one-durable-question-bound-to-that-goal.md) §§3, 6–7, 10–13, read with their recorded amendments. The completed-booking and cancellation distinctions follow the later owner rulings on [#2255](https://github.com/leonapivato/ai-assistant/issues/2255).

**Open review evidence:** [#2367](https://github.com/leonapivato/ai-assistant/issues/2367) tracks the missing user-facing interpretation detail. At this revision, [GoalSummary](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/core/types.py#L26731) still omits interpretation elements and grounds. The [earlier live QA](https://github.com/leonapivato/ai-assistant/issues/2368) also observed remembered preferences in replies without corresponding evidence-grounded interpretation elements, and outcomes remaining the original utterance. Those are observations on that run's revisions, not a fresh reproduction on this revision. The passing mechanism tests do not resolve them; a new live scenario must inspect the retained interpretation, not only the assistant's prose.

The forward-only attempt phases are an explicit refinement of #2255's conceptual return arrows. Interpretation may be revised while the attempt remains in Investigate. General continuation from a later phase has a separate unresolved case, [#2491](https://github.com/leonapivato/ai-assistant/issues/2491).

</details>
