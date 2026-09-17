[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Request lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle) → [Task lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Task-lifecycle) → **Understanding the request**

**What must the assistant understand before it can pursue the right outcome?**

Understanding establishes what the user wants, the requirements that govern it, and what would count as success. It uses the user's words, relevant conversation, remembered preferences and necessary lookups. The result is a retained **interpretation** of a goal that can be revised as the conversation develops.

Two questions are distinct: which task a message belongs to, and what that task now means. “Actually, make it Sunday” needs both answers.

## The map

```mermaid
flowchart TD
    M["User message"] --> L["Resolve an explicit reference<br/>or retrieve relevant goals"]
    L --> T{"Which task?"}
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

Goal retrieval gives preference to the current conversation while allowing a relevant goal from another conversation to be found. This follows the adopted direction described below; the earlier implementation's narrower candidate rules are retained in the expandable explanation.

## Identify the task

A conversation carries the immediate context of an ongoing exchange with the assistant. It can serve the role of short-term conversational memory without adding a separate memory mechanism. What starts or ends that immediate context, including whether elapsed time matters, remains a separate design question.

Goals represent retained work that can span conversations. **Prefer goals associated with the current conversation, while allowing relevant goals from other conversations to be retrieved.** A new conversation must not, by itself, force a new goal or require the user to find an identifier before existing work can be recognized.

An explicit goal or question reference still identifies its stored target directly. For natural-language requests, use the current conversation as a preference when finding the relevant goal, not an exclusive boundary. If the message clearly points to a goal elsewhere, that goal must remain eligible. If several goals remain plausible, ask which one; an unrelated request can still create a new goal.

For example, in a new conversation, “continue the campsite booking we discussed yesterday” should be able to retrieve that earlier goal. In a conversation already arranging a campsite booking, a vague “change the dates” favors that local work. If two bookings remain plausible, ask rather than treating conversation membership as proof of intent. Recognizing a goal does not renew its authorization or establish that its old evidence remains usable.

The retrieval trigger, ranking, candidate allowance and the information shown to the association model still need a concrete contract. A preference for this conversation does not decide whether retrieval uses one ranked list or a later expansion. In particular, the earlier eight-candidate limit is not implicitly selected for the wider retrieval design.

<details>
<summary>Earlier implementation: reference lookup, conversation candidates and the association model</summary>

The following explains the implementation inspected at ec0a23d4. Its exclusion of automatic cross-conversation goal retrieval differs from the adopted direction above and requires a contract and implementation update. It remains here to make the existing behavior and the required change understandable.

For a conversation where goal association is enabled, that implementation applies these rules in order:

1. **Resolve a structured reference.** If the incoming turn carries a reference to a stored goal or clarification question, that record identifies the task without asking a model. This means a reference carried by the interface, not merely words such as “that campsite.” If the reference cannot be resolved, that is reported and the ordinary association rules below apply.
2. **Check for candidates.** With no candidate goals, open a new goal without an association call.
3. **Ask the goal-association model once.** With candidates and no resolved reference, a separate model call judges what the latest message is about. It does this even when there is only one candidate: a conversation about a booking can still receive an unrelated question.

### What that model sees

The input consists of the latest user message, up to eight candidate goals' current outcome statements and statuses, a label identifying the focused goal when one exists, and the number of candidates omitted by the limit. Temporary labels such as `G1` and `G2` identify the candidates for this call.

Candidates are goals opened in this conversation or most recently engaged in it, including closed goals. They are ordered by most recent engagement, with goal identifier as a deterministic tie-break. The **focused goal** is the most recently engaged open goal among those candidates. Open includes a blocked goal; a completed or abandoned goal is not the focus.

This call receives **no conversation transcript, retrieved memories, detailed constraints, plan or execution history**. Those are separate inputs to later work. It judges association from the message and compact goal summaries. It cannot recover conversational detail that those summaries do not carry.

### Why the candidate set is limited

There are three separate decisions here. **Selection from supplied records** makes a model's choice resolvable: code supplies the candidates, the model returns a temporary label, and code checks that label against the same list. This prevents an invented identifier from selecting a goal. That property does not require the list to be limited to eight or to this conversation; a broader retrieval mechanism could still supply a checked list.

**Conversation-based membership** is the scope chosen for this implementation. ADR-0250 §13 implements the owner ruling that explicit cross-conversation resumption is supported while automatic cross-conversation association is deferred. Finding an older task from another conversation would require an additional candidate-search and selection design. The restriction is a delivery boundary, not a claim that such retrieval is technically impossible or inherently inappropriate.

**The eight-candidate cap** keeps the association input bounded. ADR-0250 §2 justifies eight by an assumption about how many live objectives someone would juggle in one conversation; that section supplies no measurement establishing eight as the right cutoff. The actual list also includes closed goals, so it can exceed eight even when fewer than eight tasks remain open. Selection is by engagement recency, not relevance to the new message.

The tradeoff is that a relevant goal may be omitted. The model is told how many candidates were omitted, and the response must disclose omission when the turn opens a new goal or asks which goal was meant. This makes the limit visible but does not recover the missing task. Explicitly selecting a retained goal remains the route around it. Evaluating whether these limits fit the intended experience is distinct from checking that the implementation follows them.

### The four answers

| Model answer | Meaning | What code does |
| --- | --- | --- |
| `associates`, with one goal label | The message adds to, changes, narrows, asks about or carries forward that particular goal. | Resolve the label and associate the turn with that goal. |
| `fresh` | The message is about something new. | Open a new goal. |
| `continues` | The message has no subject of its own and carries on the previous work. | Use the focused open goal; if there is none, open a new goal. |
| `undecided` | The model cannot determine which task the message concerns. | Ask the user which task they mean. |

For example, with “reserve a campsite” and “prepare a birthday dinner” as candidate goals, “change the campsite dates” can identify the booking goal; “explain eclipses” can start a new one. “Go on” can continue the focused goal. “Make it Sunday” could require clarification if either task is a plausible target. These illustrate the choices; they are not keyword rules that guarantee those outcomes.

The model is instructed that mentioning the same subject does not necessarily mean continuing the same task, and that uncertainty is an acceptable answer. There is no numerical confidence threshold: deciding whether meaning is sufficiently clear is the model's judgment. Code enforces the returned answer's structure and resolves its labels. An unreadable answer or an unusable selection leads to asking the user, with no second model call to repair the answer. A valid but mistaken selection is still possible; these checks do not prove the semantic choice correct.

### Why Continue is separate from Associate

Both can lead to the same goal and the same downstream processing. The distinction is how the target is selected. `associates` says “this message concerns this particular goal” and supplies its label. `continues` says “carry on the current work” and leaves code to select the focused open goal. “Change the campsite dates” can select the booking even while the dinner is focused; “go on” can continue the dinner without identifying its subject.

“Named goal” means the **model names a candidate label**; the user does not have to type a goal name or identifier. If the model names the focused goal using `associates`, the result is the same as `continues`. This is a distinction in the association answer, not two different kinds of ongoing task. An explicit association can also select a closed goal, whereas Continue selects only an open goal and opens a new one if none is focused.

### What the initial code checks actually do

The reference check reads an optional field supplied with the incoming message. Its type accepts exactly one of `question_id` or `goal_id`. For a question reference, the engine looks up that question in the plan store and then loads the goal identified by its `goal_id`. For a goal reference, it loads that goal directly. Finding the record establishes the target; the code does not infer a reference by searching the message for words such as “that” or “continue.”

The candidate check is a database lookup for goals whose opening conversation or most recent engagement conversation matches this conversation's identifier. The store orders and caps those records; an empty result means there is no candidate to ask a model about. This query performs no semantic similarity search.

The third step is a model call, not another deterministic meaning check. Code builds the compact input described above, calls the associator, parses its verdict and resolves the returned labels against the same candidate list. Continue takes the first open goal in the ordered list; Associate selects the returned candidate; Fresh opens a goal; Undecided constructs a question from the candidate descriptions. In the implementation the candidate database read precedes the reference lookup so the engine can also classify a reference as continuing, resuming or reopening work; a resolved reference still takes priority and skips the model call.

### When the reference path is used

In the browser's goal listing, **Answer this** attaches that clarification's identifier to the next message; **Take this up here** attaches that goal's identifier. The browser sends the selected reference alongside the message text. The CLI equivalents are `assistant ask "<answer>" --answering <question-id>` and `assistant ask "<request>" --goal <goal-id>`. A plain message without a selected reference uses ordinary association, even if its text is “yes,” “go on,” or a specific campsite name.

The conversation identifier is a different field: it tells the system which conversation's candidates to load. It does not identify a goal. The browser supplies its current conversation; CLI users continue one with `--conversation <conversation-id>` (omitting it starts a new conversation).

### Trace the examples

Assume the same conversation already holds two open goals: arranging a birthday dinner and booking a campsite. The dinner was engaged most recently. Consider each row independently, starting from that state, with no reference selected:

| Message | Reference check | Candidate lookup | Possible model answer and result |
| --- | --- | --- | --- |
| “Change the campsite dates” | No reference. | Returns dinner and campsite. | Associate with campsite → use booking goal. |
| “Go on” | No reference. | Returns dinner and campsite. | Continue → code selects focused dinner goal. |
| “Change the dinner menu” | No reference. | Returns dinner and campsite. | Associate with dinner → use dinner goal. |
| “Explain eclipses” | No reference. | Returns dinner and campsite. | Fresh → open a new goal. |
| “Make it Sunday” | No reference. | Returns dinner and campsite. | Undecided if both fit → ask which task. |

The candidate lookup returns the same goals for every row: it filters by the conversation fields, **not by the message's subject**. The model makes the semantic choice afterward. Existing candidates therefore do not force a message to continue an existing goal. The examples describe plausible answers, not guaranteed model output.

If the user instead selects **Answer this** on the campsite's clarification and submits “Sunday,” the reference lookup finds the question, obtains its campsite goal, and skips the association model. The later understanding work still needs to interpret “Sunday” as an answer to that question. In a new conversation with no candidates and no selected reference, the empty-candidate branch opens a goal directly.

If association remains unclear, it asks which task the user means before planning. It does not revise either candidate. That question is distinct from a clarification attached to a known goal. Resuming a retained goal from another conversation requires an explicit reference; relevant memory can still be retrieved across conversations without automatically associating the two tasks.

This association path is scoped by the interaction's audience. Operations treated as having an unbounded audience open their own goal without reading the candidate set or calling the associator.

</details>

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

**Adopted direction, 2026-09-17:** during the Phase 1 wiki review, the owner agreed that a conversation carries immediate conversational context and that goals must be retrievable from other conversations, with preference for goals in the current one. This changes the intended behavior previously limited by ADR-0250 §§2–4 and §13. The map and main explanation now reflect that direction. The expandable implementation explanation describes the earlier contract; no application change or passing acceptance test for the broader retrieval is claimed. The six-phase implementation handoff remains [#2255](https://github.com/leonapivato/ai-assistant/issues/2255). Candidate retrieval and association need an explicit contract update before this direction can be counted as implemented. Conversation timing, a separate short-term memory subsystem and changes to authorization are not decided here.

| Requirement checked | Implementation evidence |
| --- | --- |
| Retained interpretation, grounds and element retention | [Interpretation resolution](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/orchestration/interpretation.py#L627), governed by ADR-0249 §7 and its amendments. |
| Updated understanding reaches subsequent planning; plans target the resulting revision | [Learning loop](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/orchestration/loop.py#L2550) and [turn tests](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/tests/orchestration/test_loop_understanding.py). |
| Association, questions, unrelated turns, restart and late answers | [Goal association tests](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/tests/orchestration/test_engine_goal_association.py). |
| Association inputs, prompt and four verdicts | [Model prompt](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/planning/associator.py#L117), [candidate projection and resolution](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/orchestration/goals.py#L149), and [engine association](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/orchestration/engine.py#L9996), under ADR-0250 §§2–4 and §15. |
| Structured references and candidate database query | [Reference type](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/core/types.py#L26430), [reference lookup](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/orchestration/engine.py#L10085), and [SQLite candidate lookup](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/planning/sqlite_store.py#L2358). |
| Which user actions attach references | [Browser goal controls](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/interfaces/gateway/assets/app.js#L10656), [browser message submission](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/interfaces/gateway/assets/app.js#L6006), and [CLI flags](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/interfaces/cli.py#L1456). |
| Materiality comes from subject kind and capability declarations | [Question selection](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/orchestration/goals.py#L812) and [registry check](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/orchestration/loop.py#L3730). |
| Revision and resumption announcements | [Announcement tests](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/tests/orchestration/test_engine_goal_announcement.py). |

Ran `pytest -q` over `tests/orchestration/test_interpretation.py`, `test_loop_understanding.py`, `test_engine_goal_association.py`, `test_engine_goal_record.py` and `test_engine_goal_announcement.py`: **103 passed**. These tests exercise controlled planner output, not live semantic judgment.

The governing decisions are [ADR-0249](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/docs/adr/0249-the-goal-carries-its-interpretation-the-attempt-carries-the-phase-and-the-planner-returns-its-understanding.md) §§1, 6–9 and [ADR-0250](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/docs/adr/0250-a-turn-finds-its-goal-before-it-plans-and-a-material-ambiguity-becomes-one-durable-question-bound-to-that-goal.md) §§3, 6–7, 10–13, read with their recorded amendments. The completed-booking and cancellation distinctions follow the later owner rulings on [#2255](https://github.com/leonapivato/ai-assistant/issues/2255).

**Open review evidence:** [#2367](https://github.com/leonapivato/ai-assistant/issues/2367) tracks the missing user-facing interpretation detail. At this revision, [GoalSummary](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/core/types.py#L26731) still omits interpretation elements and grounds. The [earlier live QA](https://github.com/leonapivato/ai-assistant/issues/2368) also observed remembered preferences in replies without corresponding evidence-grounded interpretation elements, and outcomes remaining the original utterance. Those are observations on that run's revisions, not a fresh reproduction on this revision. The passing mechanism tests do not resolve them; a new live scenario must inspect the retained interpretation, not only the assistant's prose.

The forward-only attempt phases are an explicit refinement of #2255's conceptual return arrows. Interpretation may be revised while the attempt remains in Investigate. General continuation from a later phase has a separate unresolved case, [#2491](https://github.com/leonapivato/ai-assistant/issues/2491).

</details>
