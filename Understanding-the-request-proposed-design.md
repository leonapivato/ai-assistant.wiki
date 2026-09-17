[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Request lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle) → [Task lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Task-lifecycle) → **Understanding the request — proposed design**

**How does the assistant establish what the user expects from this turn?**

This page describes the proposed Phase 1 design. For the implemented behavior, read [Understanding the request](https://github.com/leonapivato/ai-assistant/wiki/Understanding-the-request).

Phase 1 is turn-centred: use the message, conversation and relevant memory to understand the result the user wants from this exchange. Requests can contain sub-requests recursively; a broader, longer-lived request can be called a goal without requiring a separate kind of entity. Relevant parent context helps interpret the message, but selecting a parent or creating a hierarchy is not a prerequisite. Deeper research needed to fulfil the request—including reading detailed retained request context—belongs in investigation. If the expected result remains materially unclear, retain the working understanding and ask a focused clarification.

## The map

```mermaid
flowchart TD
    A["Receive the user message"] --> B["Assemble request context<br/>Message, conversation, relevant memory,<br/>current context and optional saved discussion"]
    B -->|Request context| C["Understand the request - one model call<br/>Resolve intent, references and request relationships<br/>Assess ambiguity and misunderstandings"]
    C -->|Needs clarification| F["Save the affected understanding<br/>Ask a focused question"]
    F --> G["Retain unresolved work<br/>until a later turn"]
    G -.->|User sends another message| A
    C -->|Ready for investigation| H["Retain understood requests,<br/>relationships and unresolved concerns"]
    H --> I["Phase 2: Investigate what is needed<br/>to fulfil this request"]
```

The combined understanding node makes one model call for both interpretation and assessment of ambiguity or possible misunderstandings. Both outgoing paths carry its output, **request understanding**; their labels show the model's clarification recommendation, which code follows after validating the output. There is no separate assessment at a routing node. **Ready for investigation** means the request is understood sufficiently to investigate, not that every fact is known or an action is authorized. Other boxes describe responsibilities without prescribing model-call counts. Every message starts a new turn, but a reply linked to a saved clarification updates the retained understanding rather than starting the original request from scratch. An unrelated message gets its own interpretation without discarding the earlier work.

One turn can contain several requests. The clarification decision applies to the affected request and anything that depends on it, not automatically to the entire message. Other independent requests can proceed through the handoff in the same turn. The waiting branch retains data; it does not leave an active turn running while the user is absent.

The investigation box marks the handoff, not a requirement to perform a lookup for every request. Later findings can reopen an affected part of understanding without erasing settled context or repeating the entire process.

## Requests, sub-requests and the current turn

A **request** describes an outcome the user wants. It can remain open across turns and conversations, retaining context, constraints, decisions and unresolved questions. A **sub-request** is a request whose result helps fulfil another request, its parent. The same relationship can recur at further levels.

A **goal** is a broader or longer-lived request, not a separate conceptual type. A top-level request has no parent; that position alone does not make it long-running. “What's the weather?” can be a complete standalone request. “Book dinner” can have sub-requests without an invented “organize my life” goal above it.

The **turn objective** is what the user wants accomplished in the current exchange. A new message may supply an answer, create a sub-request, revise an existing request or start independent work. Interpret it afresh in the relevant context; the existing hierarchy must not force every message into the parent's unfinished objective.

Each request can have its own understanding, expected outcome, constraints, findings and unresolved decisions. This is a conceptual model, not a required recursive database schema or an instruction to create a record for every tool step. An execution attempt tracks an effort to carry out work; its identity and lifetime are separate implementation questions.

### Dinner example: a sub-request helps resolve a parent decision

The user asks “Book dinner.” The assistant asks which date. The user replies “Which dates are cheapest?”

```text
Request: Book dinner
  Unresolved decision: choose a date
  Sub-request: compare prices across possible dates
    Unresolved decision, if needed: acceptable date range
```

The date question is **an unresolved decision**, not automatically a request of its own. The price comparison is a sub-request because the user asks the assistant to do work that helps make that decision. That sub-request can itself need clarification or further sub-requests; the structure is recursive, not a special two-level arrangement.

| Later message | Relationship and current objective |
| --- | --- |
| “Saturday.” | Supply the booking request's missing date decision; reassess remaining requirements. |
| “Which dates are cheapest?” | Create a comparison sub-request; keep the parent's date decision open. |
| “Any evening next week.” | In answer to the comparison's range question, constrain that sub-request without choosing a booking date. |
| “Actually, just recommend a restaurant; don't book.” | Revise the requested scope; do not treat this as merely another missing-field answer. |
| An unrelated email-summary request | Handle independent work without silently resolving or abandoning the dinner request. |

If the comparison establishes that Tuesday and Wednesday are cheapest, it completes that sub-request and contributes findings to the parent. It does **not** choose a date, authorize a booking or complete the parent. The assistant may ask which date the user prefers.

If the user already instructed “choose the cheapest date,” the result may support continuation under that instruction, subject to unresolved ties, evidence, scope and authorization checks. Completing a child alone supplies no new authority and implies no unattended scheduling.

A request's completion is assessed against its own expected outcome. Answering “Would Riverside suit us?” can complete an assessment sub-request while a trip or booking request remains open.

## Assemble request context

The output of this node is the **request context**: the assembled inputs needed to interpret the latest message. This names the information handed onward, not a new memory store, an already understood request or a required new code type. Keep its components distinguishable rather than flattening their sources and authority into one undifferentiated summary.

A conversation carries the immediate context of an exchange. It can serve as short-term conversational memory in that sense; this proposal adds no separate short-term memory subsystem and selects no time-based conversation lifecycle.

Use the user's actual message alongside recent discussion, relevant memory and any saved understanding the message continues. General knowledge of broader requests can be present in memory; Phase 1 need not load a parent's full history or every descendant before it can understand a related question.

| Component | Where it comes from | What it contributes |
| --- | --- | --- |
| Latest message and any explicit references | The incoming user turn. | The user's actual words and any supplied reference to retained work or a question. |
| Recent conversation | The conversation's retained recent messages, including the assistant's questions and options. | Context for “the second option,” “Saturday” or “that booking.” |
| Relevant beliefs and past episodes | Selective retrieval from the memory store. | Established preferences, earlier discussion and general knowledge of ongoing work. |
| Current-context snapshot | Context assembly from the clock and applicable permitted context sources, separate from semantic memory retrieval. | Situational facts, particularly the reference date and applicable timezone. Which additional facets should be included automatically remains a separate policy choice. |
| Relevant saved unresolved discussion, if any | Saved request state, loaded when an explicit reference or contextual connection identifies potentially continued work. Exact lookup and routing remain to be specified. | The earlier request, settled understanding, open concerns, the question awaiting an answer and relevant parent/sub-request references when established. This should not depend on the saved question ranking among ordinary memory-search results. |

**When there is no relevant saved unresolved discussion, that component is empty.** Do not invent a pending question or parent request, or create a clarification record just to fill it. The model still receives the rest of the request context. Unrelated pending work is not automatically attached, and a failed lookup must not be treated as proof that no pending work exists.

Recent conversation and retrieved beliefs/episodes form the memory supply discussed here. Current context and saved discussion are separate contributions alongside that supply, not extra records competing for its retrieval allowance. For example, when a saved discussion already establishes Riverside and two people but asks “How many nights?”, a new message of “Two” is supplied alongside that checkpoint so the model can interpret it in context.

Use targeted memory retrieval when the recent exchange is insufficient to understand a reference. A semantic query should include what the conversation has already established, not just an isolated phrase such as “the other one.” Known references and applicable structured filters can narrow retrieval. Search results are possible context, not proof that an interpretation is correct. A failed or incomplete lookup remains an information gap.

Current-conversation context is the natural starting point for a vague continuation, not a fence around relevant history. A new conversation can refer to earlier work. Absence from the recent exchange does not establish that a request is new, and local context must not override a clear reference elsewhere.

Retrieval is selective: a self-contained request need not trigger a memory search, and already available context need not be fetched again. Exact context windows, search mechanisms and prompt structure are implementation choices to specify separately. Reads and disclosure remain subject to applicable privacy and permission rules; even a clarification question can reveal private history.

## Interpret what is expected this turn

The **request context is supplied to a model**, together with the system instructions for interpreting the turn and assessing ambiguity and possible misunderstandings. One call performs both responsibilities and returns **request understanding**, the working interpretation and assessment described below. Gathering context alone does not establish the user's intent. The model provider, exact prompt and output schema remain implementation choices; interpretation and ambiguity assessment share this call.

Keep the original message distinct from the assistant's interpretation. Establish the expected result, its scope, known constraints and conditions, and the references necessary to understand it. Distinguish what the user stated from remembered context and assistant inference.

For “Would Riverside work for our trip?”, an illustrative understanding is:

> Assess Riverside for the camping trip discussed earlier. Give a recommendation, not a booking. Known preference: somewhere quiet. Detailed suitability still needs investigation.

A parent request may ultimately ask for a reservation. That does not make the current request permission to book. Likewise, “Would Monday work better?” is exploration, while “Let's choose Monday” records a decision.

There is **no mandatory goal-selection or parent-selection stage and no mandatory second resolution pass through detailed parent context**. The same understanding call resolves the current objective and its relationship to ongoing work where available context establishes it. If which trip the user means is materially unclear, clarify the reference. If the request is clear and what is missing is detail needed to answer it, carry that research need into investigation.

### Relate the message to retained requests

Alongside the current objective, request understanding identifies whether the message answers an unresolved question, continues or revises a retained request, asks for a supporting sub-request, or starts independent work. These are descriptions of meaning, not a fixed exclusive enum: “Saturday—but compare prices first” both supplies a detail and asks for supporting work.

Keep parent links grounded in the message and supplied context. If a material relationship remains ambiguous, ask; do not automatically attach new work to the most recent or top-level request.

### Several requests or parts of one request?

As part of interpreting this turn's objective, identify distinct requested outcomes and whether they are independent, dependent or parts of one outcome. This is a model judgment about meaning, not a rule that splits at every “and” or turns each mentioned action into a separate request. No separate workflow stage is required.

| Message | Relationship to preserve |
| --- | --- |
| “What's the weather tomorrow, and summarize this email.” | Two independent requests, sharing the original turn and context. |
| “Check the weather and, if it's dry, book the campsite.” | One conditional request; checking the weather does not detach the booking from its condition. |
| “Compare Riverside and Hilltop, then book whichever is quieter.” | One request with dependent actions; the comparison determines the booking target. |
| “Find a train and a hotel, keeping the total under $200.” | Distinct outcomes with a shared budget; neither receives an independent $200 allowance. |

Separate understandings are not literally separate turns. Preserve the original message, shared context, applicable constraints, conditions and any user-requested ordering. Keep a request together when splitting it would change its meaning. Do not turn one intended action into several merely because fulfilling it will require several steps. A sub-request expresses a distinct supporting outcome, not every internal read or action. When a parent/sub-request representation is useful, it must preserve the same shared conditions and dependencies, not make the children independent.

Phase 1 supplies those relationships; later planning determines sequential or parallel handling within them. Clarification about one independent request need not block another: the assistant can answer a clear weather question while asking which campsite the user means. A request that depends on the unresolved part must retain that dependency.

## Assess ambiguity and possible misunderstandings

Within the same model call, assess whether available context leaves a material ambiguity, missing user decision or possible misunderstanding that requires clarification to understand this turn's request. This is not a second pass or a demand to settle every detail of a larger goal before proceeding. The model returns its assessment as part of request understanding, determining which outgoing path applies to each request.

Consider conflicting interpretations, relevant preferences, apparent contradictions and possible accidental repeats. An unusual request is not automatically a mistake, a remembered preference does not automatically override an explicit current choice, and an inference is not automatically unresolved.

| Situation | Phase 1 response |
| --- | --- |
| “Book our usual campsite,” with two equally plausible referents | Ask which campsite the user means. |
| “Find campsite options under $100,” with the budget period unclear | If useful comparison can proceed without assuming the period, retain that concern and require clear price presentation. Otherwise clarify. |
| “Book the campsite,” when available context records a matching completed booking | Establish whether the user intends an additional booking rather than silently treating it as a retry. |
| “Book another pitch,” where the additional intent is clear | Preserve that intent; repetition alone need not trigger a question. |
| “I'd like a lively campsite this time,” despite a quiet-campsite preference | Respect the explicit change rather than treating the preference as a prohibition. |

Save a possible misunderstanding as a **concern, not a fact about the user**: what might be wrong, the supporting context, why it matters, what would settle it and whether it remains open. Distinguish a concern resolved by context from one still unresolved but not preventing useful investigation. Retain multiple concerns even when asking about only one; resolve dependencies before asking questions whose meaning depends on an earlier answer.

This judgment and request resolution belong to the combined model node; the separate prose sections explain its two responsibilities. Semantic judgment remains fallible. Absence of a concern does not authorize an action, prove a prerequisite or replace later duplicate-action protection.

## Output: request understanding

**Request understanding** is the structured result of that one model call. It can contain a partial interpretation where clarification is needed; its name does not claim that every uncertainty has been resolved. It is not an answer, an action plan or authorization to act.

| Part of the output | What it carries onward |
| --- | --- |
| Requested outcomes and scope | What the user expects this turn, constraints and conditions, and relevant boundaries such as “compare, do not book.” |
| Resolved references and grounding | What “our trip” or “the second option” refers to; which statements came from the user, supplied context or inference, with references back to that context. |
| Relationships and updates to requests | Whether the message answers a question, continues or revises retained work, creates a supporting sub-request with a grounded parent reference, or starts independent work; dependencies, shared constraints and requested ordering. One message can do several of these. |
| Concerns and information gaps | Ambiguity, missing user decisions, possible misunderstandings and facts still needing investigation; why a concern matters and which request it affects. |
| Clarification recommendation | For each request, whether clarification is needed to understand it; if so, the decision needing an answer and a proposed focused question. If not, no clarification question is required. |

The model node's outgoing paths follow the validated clarification recommendation. **Needs clarification:** retain the request understanding and relevant context, save the unresolved point and present the focused question. **Ready for investigation:** retain the request understanding and pass it to investigation with its supporting context and remaining research needs. Both paths carry the same kind of output; a separate model call does not choose between them. Preserve dependencies so an independent ready request can proceed while another waits.

Code validates the output's structure and references before routing; a missing or malformed recommendation is not silently treated as “no clarification needed.” Exact failure handling remains an implementation contract. This validation checks that the result is usable, not that the model's semantic judgment is correct. The original request context remains available alongside the understanding rather than being replaced by an untraceable model summary.

For example, “Would Riverside work for our trip?” can return: assess suitability, do not book; trip reference resolved from the supplied context; quiet-campsite preference grounded in memory; facilities still need investigation; no clarification needed. If two trips remain equally plausible and the choice materially changes the assessment, it instead carries that concern and a focused question about which trip the user means.

## Clarify without restarting the request

When clarification is needed, save the working understanding before presenting the focused question. Retain the original request and relevant follow-ups, settled references and requirements with their sources, open concerns, the question being asked and the decision that needs its answer. Retain relevant parent/sub-request references when established. Bind the open decision to the request it concerns; a standalone request can save a question without inventing a parent.

The saved point is **durable data about unfinished understanding**, not a suspended model call. The current turn returns its question, alongside the handling of any other independent requests, and ends. A later turn reconstructs the relevant context from those records, including after a process restart. If a child request asks its own clarification, retain the child's question and the parent's still-open decision separately; answering one is not automatically answering the other.

For example, a booking request may already establish the campsite, arrival date and spending limit while leaving the length of stay open. Save those findings and ask “How many nights?” A reply of “Two nights” updates that requirement and returns to the ambiguity check; it does not require finding the campsite again.

### Interpret the next message in context

An explicit question reference can identify an answer directly. Otherwise use the message and relevant conversation to establish what it continues. Do not assume every later message answers the last question, or apply an ambiguous reply to whichever request was most recent.

**A clarification reply updates both the saved understanding and what the user wants to happen next.** Interpret the whole new message, including changes of scope, added requests and instructions to pause or stop; do not merely extract an answer into a missing field. Resuming understanding does not mean resuming the old action unchanged.

For example, “Two nights—but just show me the prices first” settles the duration while changing this turn's objective to a price comparison. Treat the requested comparison as a supporting sub-request when that relationship is established. Keep the booking pending and do not resume it automatically. The new instruction governs what happens next; retained context supplies continuity, not permission to ignore that change.

| Next message or change | Continuation |
| --- | --- |
| A clear answer to the saved question | Apply the answer to the affected part and reassess remaining concerns. |
| “Two nights—but just show me the prices first” | Record the duration and the price-comparison sub-request; investigate prices without automatically proceeding to book. |
| A partial answer, such as “a few” nights | Retain what it establishes, ask a useful follow-up if needed and end the turn again. |
| “I don't know—which duration would you recommend?” | Understand a recommendation sub-request that helps the user decide; keep the parent's duration choice unresolved. |
| An unrelated request | Handle it normally; do not discard or silently resolve the earlier discussion. |
| “Actually, I mean a different trip” | Revisit the affected reference and interpretation, retaining findings that still apply. |
| An answer that could address two saved questions | Clarify the connection before updating either understanding. |

Receiving an answer is not the same as resolving the question. An unhelpful answer can leave the work waiting again; improve the question or help the user decide rather than mechanically repeat it. There is no internal loop waiting for the user and no automatic reminder implied by this workflow.

Saved understanding must not silently lose or apply an answer twice after a restart or competing update. Changed shared context needs reconciliation before an answer overwrites a later decision. Persistence and recovery mechanisms are implementation contracts, not additional Phase 1 steps.

### Waiting is not abandonment

Time passing or discussing something else supplies neither an answer nor a decision to abandon the work. The unresolved discussion remains something the user can return to, subject to explicit data-retention rules. No active turn runs while it waits.

A late reply may require reassessing context that changed; retaining progress does not freeze evidence or authority at the time of the question. If needed context has actually been deleted, acknowledge the gap and ask for what is necessary rather than pretending to remember it. Exact expiry and content-retention rules remain open; this proposal does not silently inherit a 72-hour conversational cutoff or promise indefinite retention.

## Hand off to investigation

Phase 1 hands off the understood **turn objective**: its requested outcomes, relevant scope and constraints, relationships between requests, supporting context and any unresolved concerns. Include changes made by the latest message and distinguish requests ready for investigation from those awaiting clarification. It has established what result is wanted, not necessarily all the facts needed to deliver it.

| Question | Responsibility |
| --- | --- |
| Is the user asking for an opinion about Riverside or asking to book it? | Understand the current request. |
| What does “our trip” refer to in this exchange? | Understand using conversation, relevant memory and clarification if necessary. |
| What detailed requirements and prior decisions apply to that trip? | Investigate the relevant retained request context where needed; reuse context already available. |
| Does Riverside suit those requirements? | Investigate relevant campsite information. |
| What is the weather at the intended location? | Investigate the forecast or current conditions needed to answer the weather request. |

The boundary is the purpose of the work: **establishing what was asked versus gathering what is needed to fulfil it**. General parent-request context may already resolve the message through memory. Detailed research into retained requests is one investigation source alongside webpages and calendars, not a compulsory Phase 1 pass.

If investigation reveals that the understood request rests on a mistaken reference or conflicting decisions, reopen the affected understanding and clarify where needed. Do not push through an ambiguity merely because Phase 1 previously handed off, and do not redo unaffected work. The later phases' execution, authorization and verification designs are outside this page's scope.

## Develop requests across exchanges and propagate results

A broader request is not a form completed in one turn. The user can explore options, ask for opinions, change preferences and make decisions across conversations. A new message need not answer a formal saved question to contribute to that work. Supporting requests can themselves have sub-requests; none must be forced into a separate “goal” type.

Retain relevant contributions and completed child results with their request relationships and sources. Preserve their standing: a suggestion is not a decision, an option is not a requirement, a hypothetical date is not an agreed date, and a suspected misunderstanding is not a confirmed user mistake. Later corrections update applicable understanding without silently rewriting the historical basis of an earlier response, subject to retention rules. Do not automatically promote task-specific concerns into long-term memory about the user.

Child completion makes its findings available for the parent's next relevant evaluation; it does not itself mark the parent complete or settle its remaining user decisions. Reuse results only where still applicable. An established parent instruction may already state how a result should be used, but the child does not mint that instruction or widen its authority. Shared constraints and budgets keep their original scope rather than becoming a fresh allowance for each child.

Appending context is how progress is retained, not the sole purpose of the turn. The requested result might be advice, a comparison, a decision update or an action. A standalone answer need not contribute to any parent.

Continuing an unfinished booking, modifying an existing booking and requesting an additional booking are different intentions. Preserve that distinction for later phases. Request nesting must not erase stable intended-action identity, completed or uncertain effects, or execution's duplicate-effect safeguards. Exact storage, invalidation and attempt ownership remain contracts to design, not consequences implied by drawing a hierarchy.

## Examples for reviewing the proposal

| Situation | Intended behavior |
| --- | --- |
| “What's the weather outside?” with a known intended location | Establish a standalone weather request; no parent search or creation is required. |
| “The second option,” immediately after comparing two campsites | Resolve the reference from the exchange without a compulsory memory search. |
| New conversation: “What do you think of Riverside for our trip?” | Use relevant memory to understand the trip reference; retrieve deeper trip details during investigation if needed. |
| A clear assessment sub-request concerning a booking | Complete the assessment against its own outcome; do not expand it into booking. |
| The user asks which dinner dates are cheapest while the booking date is unanswered | Complete a comparison sub-request and make its findings available to the parent; leave date selection open unless an existing instruction settles it. |
| The comparison itself needs an acceptable date range | Save clarification on that sub-request while retaining the parent's unresolved booking-date decision. |
| Available context suggests the requested booking already succeeded | Record the possible accidental repeat and clarify additional intent when needed. |
| A clear answer arrives after unrelated turns or a restart | Resume the retained understanding, reconcile relevant changes and update only affected parts. |
| Investigation discovers conflicting trip dates | Reopen the relevant ambiguity, not the entire original understanding process. |
| One message asks an independent weather question and an ambiguous booking question | Preserve both requests; allow the weather response while clarifying the booking. |
| A booking is conditional on a weather check | Preserve one conditional request rather than separate an unconditional booking from its prerequisite. |
| Several requested outcomes share a total spending limit | Retain the shared limit and its scope, not a fresh allowance per outcome. |
| A duration answer also asks to see prices before booking | Resolve the duration and change the turn objective; do not automatically resume the saved booking request. |

These are proposed review cases, not reports of passing tests.

## Decisions still open

- How recursive requests, parent references, current-turn objectives and saved clarifications map onto durable records and existing attempt contracts; this proposal requires no separate ongoing-goal type.
- How relevant retained-request knowledge is represented in memory, refreshed and traced to its sources, without loading the whole hierarchy or treating an old summary as authoritative current state.
- How child findings are linked, checked for continued applicability and made available to parents; how revisions affect dependent work while preserving shared constraints, authority and intended-action identity.
- Context windows, retrieval triggers, effort bounds and the implementation of the clarification judgment.
- Answer routing, recoverable updates and handling of concurrent changes to shared context.
- Expiry, deletion and retention of unresolved discussions and resolved concerns, including late replies after content removal.
- When independent questions should be grouped, and how conversation activity is delimited.

These contracts need decisions and validation before the proposal is represented as implemented behavior.

## Related pages

The proposal and its implementation considerations are tracked in [#2517](https://github.com/leonapivato/ai-assistant/issues/2517). Updating this explanation does not amend an ADR or assign a milestone.

| Page | What you’ll understand |
| --- | --- |
| [Understanding the request](https://github.com/leonapivato/ai-assistant/wiki/Understanding-the-request) | The current implementation, kept separate from this turn-centred proposal. |

<details>
<summary>Design sources and implementation boundary</summary>

Prepared during the owner's Phase 1 review on 2026-09-17, following the six-phase work described in [#2255](https://github.com/leonapivato/ai-assistant/issues/2255). The owner requested separate current-implementation and proposed-design pages. The current direction makes Phase 1 about the expected result of this turn, using conversation and relevant memory. The owner refined this direction to recursive requests and sub-requests: a goal is a broader request, not a mandatory separate conceptual type. Detailed research into retained parent context stays in investigation. Mandatory goal selection and the earlier proposal's second goal-context resolution pass are removed. Clarification continuation, retained concerns and continuity across conversations remain part of the proposal.

The owner also agreed that interpretation identifies separate requests without breaking shared conditions or dependencies, with scheduling left to later planning. A clarification reply can revise the current turn's objective as well as resolve an earlier question. These are responsibilities within the existing interpretation and clarification flow, not additional phases or a claim that model judgment is mechanically proven.

The implementation baseline inspected is [ec0a23d4](https://github.com/leonapivato/ai-assistant/commit/ec0a23d4e46b0578032460441dc09b2a1d0acab9). The engine's [association path](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/orchestration/engine.py#L10001) and the code and tests cited on the implementation page establish the existing goal-first behavior, not this proposal. No application code or ADR is changed by this page, and no passing test or live demonstration of the proposed workflow is claimed.

The request-context handoff builds on existing mechanisms rather than requiring general retrieval from scratch. At this baseline, [application wiring](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/app/composition.py#L1987) supplies separate limits of up to 30 beliefs and 30 recalled episodes, alongside recent conversation; those figures describe today's configuration, not mandatory proposed-design limits. [The loop](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/orchestration/loop.py#L2420) separately assembles current context and retrieves using the already selected goal's statement. [CurrentContext](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/core/types.py#L5062) carries temporal fields and optional calendar/email facets. [The engine](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/src/ai_assistant/orchestration/engine.py#L10300) loads a selected goal's open question, whose text enters the goal brief; that narrower implemented mechanism is not the richer saved discussion proposed above. Naming the assembled input “request context” changes no existing contract by itself.

The proposal requires explicit changes to existing contracts, not merely a different diagram:

- [ADR-0249](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/docs/adr/0249-the-goal-carries-its-interpretation-the-attempt-carries-the-phase-and-the-planner-returns-its-understanding.md) §§1 and 7–9 locate interpretation on the goal and supply an already selected goal to the planner. Mapping recursive requests, their current-turn objectives and their attempts onto these goal-owned records needs an explicit contract change; the proposal does not require a second ongoing-goal type.
- [ADR-0250](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/docs/adr/0250-a-turn-finds-its-goal-before-it-plans-and-a-material-ambiguity-becomes-one-durable-question-bound-to-that-goal.md) §§2–4 and 13 define goal-first association and restricted automatic cross-conversation selection. Section 6 ties clarification partly to a proposed plan's side-effecting capabilities; the turn-centred judgment above is not a claim that this existing test already implements the proposal.
- ADR-0250 §§8 and 11–12 specify goal-bound questions, one open question per goal, default 72-hour expiry, removal of question content on settlement and answer-write ordering that accepts a lost-answer crash window. Richer saved understanding, standalone clarification and recoverable answer application must explicitly reconcile or amend those rules rather than preserve hidden copies or silently override retention.
- ADR-0250 §15 restricts disclosure of stored goal content on channels with unbounded audiences. Broader contextual understanding does not itself widen disclosure permission.
- [ADR-0265](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/docs/adr/0265-an-intended-action-has-a-stable-identity-minted-once-and-linked-to-the-goal-elements-it-serves.md), read with [ADR-0269](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/docs/adr/0269-a-serves-link-is-checked-against-every-revision-the-goal-holds-not-the-one-current-at-the-append.md), distinguishes intended actions within a goal. It informs the difference between an additional booking and a retry, without making Phase 1 responsible for execution's duplicate-action checks.

</details>
