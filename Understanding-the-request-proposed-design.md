[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Request lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle) → [Task lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Task-lifecycle) → **Understanding the request — proposed design**

**How should the assistant use context to understand a message before deciding which goal it concerns?**

This page describes the proposed Phase 1 design. It is the place to develop and review the changes together. For the implemented behavior, read [Understanding the request](https://github.com/leonapivato/ai-assistant/wiki/Understanding-the-request).

Understanding starts with the incoming message in its conversational context. Relevant evidence and retained goals help establish what the user means. Once the assistant has enough information to identify an existing goal or a new request, it forms the complete understanding of that work: the outcome, requirements and success criteria. Material ambiguity leads to clarification.

## The map

```mermaid
flowchart TD
    M["Message, conversation context<br/>and any explicit reference"] --> I["Interpret what the message refers to"]
    I --> R["Retrieve relevant evidence and goals<br/>Prefer this conversation, allow others"]
    R -.->|Findings clarify meaning| I
    R --> T{"Enough understanding<br/>to identify the task?"}
    T -->|Existing goal| G["Load retained requirements<br/>and progress"]
    T -->|New request| N["Form a new goal"]
    T -->|Unresolved ambiguity| Q["Ask which task or meaning"]
    Q -.->|Later answer with context| I
    G --> U["Form or revise the complete understanding"]
    N --> U
    U --> A{"Material ambiguity remains<br/>about the requirements?"}
    A -->|Yes| C["Clarify before affected action"]
    C -.->|Later answer with context| I
    A -->|No| H["Retain the understanding<br/>Continue to feasibility investigation"]
```

The diagram shows responsibilities and the information they depend on. It does not prescribe separate models, services or a model call per box. Retrieval is used where needed. The return arrow allows a finding to clarify meaning; it is not an unbounded search loop. Bounds and stopping behavior still need a concrete contract.

A valid explicit reference can establish the target directly. It does not require searching for a goal already identified, and the associated question or goal provides context for interpreting the message. Without such a reference, interpretation in context precedes the selection decision.

## Conversation as immediate context

A conversation carries the immediate context of an ongoing exchange with the assistant. In this sense it can serve as short-term conversational memory. This proposal does not add a separate short-term memory subsystem.

The recent discussion helps explain expressions such as “the second option,” “that booking” or “make it Sunday.” The assistant needs that context when identifying the task, not only after it has chosen a goal. Which history is supplied, how much is retained in the active input, and what starts or ends a conversation remain design questions. A time-based conversation lifecycle has not been selected.

Goals describe retained work that can outlive an exchange. Starting a new conversation changes the immediate context; it does not by itself establish that the user is starting new work.

## Identify the task through interpretation

There are two connected judgments:

1. **Understand the incoming message enough to identify the work.** Resolve references using the conversation and useful evidence. Retrieve candidate goals when the message may concern existing work.
2. **Establish what that work now means.** Combine the interpreted message with the selected goal's existing requirements and progress, or form a new goal when the request is new.

The first judgment need not resolve every booking detail. It needs enough meaning to select the right task without silently changing another one. The second can expose further questions about dates, constraints or success criteria. Finding a goal can also clarify the first judgment, so interpretation and retrieval can inform each other.

For example, “let's go with the second option” first needs the preceding exchange to establish what the options were. Those options may identify a campsite task. Only then can the assistant update that task with the selected option and determine which requirements remain unsettled.

## Find goals across conversations

**Give preference to goals associated with the current conversation, while allowing relevant goals from other conversations to be retrieved.** Conversation membership helps interpret an underspecified continuation, but does not exclude a clearly relevant goal elsewhere.

The assistant should be able to recognize “continue the campsite booking we discussed yesterday” in a new conversation without requiring the user to select a goal identifier. An empty set of goals in the new conversation is therefore not enough to classify the message as a new request.

If several goals remain plausible after useful context and retrieval, ask which one. A clearly unrelated request can create a new goal. Goals retrieved from elsewhere remain stored records that code can resolve; broader retrieval does not require accepting invented identifiers from a model.

The exact retrieval method and the strength of the conversation preference are not fixed here. The proposal does not choose between a single ranked list and a later expansion of an initial list, and does not carry forward the implementation's fixed eight-candidate cap as a new requirement. Whether the model still returns separate Continue and Associate answers is also an implementation-contract question.

## Record the meaning

| Part of the interpretation | Meaning | Campsite example |
| --- | --- | --- |
| Outcome | The result being sought. | A reservation for the intended campsite and stay. |
| Constraints | Bounds on an acceptable way to achieve it. | Relevant spending, party and booking requirements. |
| Conditions | What must hold for the action to be appropriate. | Book only if the agreed dry-weather condition holds. |
| Success criteria | What evidence would establish completion. | A confirmed reservation matching the requested stay and requirements. |

Retain where requirements came from: the user's words, relevant evidence or preferences, or an assistant inference. A remembered spending preference can inform the task when applicable; this does not settle a blanket rule that every remembered preference always becomes a binding constraint.

The original message remains distinct from the understood objective. When only a date changes, carry forward the unaffected requirements and their grounds. The completed interpretation belongs with the goal so later planning and verification can use it. A prose reply that mentions a preference is not a substitute for recording a requirement that subsequent decisions must honor.

## Clarify material ambiguity

Use relevant context and available evidence before asking the user to supply something the assistant can already establish. Ask when unresolved meaning would materially change the selected task, the requested outcome, the acceptable actions or the completion criteria.

An inference is not automatically a reason to ask. “Next weekend” may have a sufficiently clear interpretation in context. Conversely, finding two plausible campsite bookings is a reason to ask even if one belongs to this conversation.

There are two places a question may arise: before a goal has been identified, and after the goal is known but a requirement is unclear. The representation and resumption of questions raised before goal selection still need to be specified. The diagram does not assume such a question can already be stored against a selected goal.

Recognizing a goal and settling its meaning do not grant permission, refresh old evidence or prove an action prerequisite. Those checks remain responsibilities of the later phases and of any reads performed during understanding.

## The campsite boundary

For “Reserve our usual campsite for next weekend, but only if it will be dry,” interpretation can use conversation and remembered trips to identify the campsite, stay and relevant requirements. Goal retrieval establishes whether this continues work already underway or requests something new.

| Question | Responsibility |
| --- | --- |
| What does “usual campsite” refer to? | Understand, using history and clarification where needed. |
| Is this continuing an earlier booking task? | Understand, using context and candidate goals across conversations. |
| Which dates and what meaning of “dry” does the user intend? | Understand the requirements. |
| Does the forecast satisfy the condition? | Investigate feasibility. |
| Is a suitable reservation available at acceptable terms? | Investigate feasibility. |

Understanding a conditional request does not require already knowing the forecast or availability. No campsite, dates, amount or numerical definition of “dry” is selected by this example.

The handoff is: “I know which work you mean, what result you want, and the conditions under which you want it. I still need to establish whether those conditions can be met.”

## Revise without losing the task

Later discoveries may reopen meaning. If the campsite has closed, choosing a replacement may require a user decision. Keep unaffected requirements, recorded findings and completed effects; reassess which findings apply to the revised request.

A correction to an unfinished task can update its interpretation. A requested change after a completed booking is new work concerning a real result, not permission to replay the original booking. Likewise, stopping the assistant's work and cancelling an existing reservation are different requests. Clarify that distinction when necessary.

Retrieving an older goal must bring enough of its state to distinguish unfinished work, completed results and uncertain effects. Remembering the goal does not make expired authority current or an old forecast fresh.

## Examples for reviewing the proposal

| Situation | Intended behavior |
| --- | --- |
| “The second option,” after an exchange comparing two campsites | Use that exchange to resolve the reference before selecting and updating the task. |
| New conversation: “Continue yesterday's campsite booking” | Retrieve the earlier task and associate when sufficiently clear. |
| Current conversation has a dinner task; the message clearly refers to an earlier booking | Allow the booking to be selected despite the local preference. |
| Two booking goals remain plausible | Ask which one without modifying either. |
| “Explain eclipses” while other goals exist | Recognize new work without forcing it into an existing goal. |
| An explicit answer to a stored goal question | Resolve the reference and interpret the answer using the question and task context. |
| “Make it Sunday” changes only the stay dates | Keep unaffected constraints and account for any already completed reservation. |

These are proposed review cases, not reports of passing tests.

## Decisions still open

The direction establishes interpretation before natural-language goal selection, retrieval across conversations, and a preference for the current conversation. It does not yet specify:

- Which conversation context and goal details reach the interpretation stage.
- How candidate retrieval is triggered, ranked, bounded and expanded.
- What ends an unproductive interpretation/retrieval cycle.
- How questions raised before goal selection are retained and answered.
- How these responsibilities fit into existing model calls and attempt records.
- Whether conversation activity is delimited by user action, time or another rule.

These choices need concrete contracts and validation before the proposal is represented as implemented behavior.

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Understanding the request](https://github.com/leonapivato/ai-assistant/wiki/Understanding-the-request) | The current implementation: goal selection before the planner receives richer context and evidence. |

<details>
<summary>Design sources and implementation boundary</summary>

Prepared during the owner's Phase 1 review on 2026-09-17. The owner adopted retrieval of goals across conversations with preference for this conversation. The subsequent discussion proposed using conversation and evidence to interpret the incoming message before selecting a goal. The owner requested a separate page containing this proposed design, with the original page reserved for the current implementation.

The six-phase requirements and campsite walkthrough originate in [#2255](https://github.com/leonapivato/ai-assistant/issues/2255). Its later owner rulings inform the distinction between continuing an unfinished task, requesting a change to a completed booking and abandoning work.

The proposal changes the boundary established by [ADR-0250](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/docs/adr/0250-a-turn-finds-its-goal-before-it-plans-and-a-material-ambiguity-becomes-one-durable-question-bound-to-that-goal.md) §§2–4 and §13: conversation-scoped candidates, a restricted association input and explicit-reference-only cross-conversation resumption. The existing planner takes an already selected goal under [ADR-0249](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/docs/adr/0249-the-goal-carries-its-interpretation-the-attempt-carries-the-phase-and-the-planner-returns-its-understanding.md) §7. The proposed interpretation stage therefore needs an explicit contract decision rather than assuming the existing planner already accepts an unassociated request.

Code and tests cited on the implementation page establish the earlier behavior at [ec0a23d4](https://github.com/leonapivato/ai-assistant/commit/ec0a23d4e46b0578032460441dc09b2a1d0acab9). They do not establish this proposal. This page creates no application code change and claims no live demonstration or passing acceptance result for the new design.

</details>
