[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Request lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle) → [Task lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Task-lifecycle) → **Understanding the request — proposed design**

**How should the assistant use context to understand a message before deciding which goal it concerns?**

This page describes the proposed Phase 1 design. It is the place to develop and review the changes together. For the implemented behavior, read [Understanding the request](https://github.com/leonapivato/ai-assistant/wiki/Understanding-the-request).

Understanding first resolves the message using conversation context and relevant memory. It then finds whether that request belongs to an existing goal or starts new work. An existing goal contributes additional context for a second resolution pass; a new goal contributes none and skips that pass. Once the available context has been used, material ambiguity or a missing user decision leads to clarification. The answer resumes the retained work at the point that needed it.

## The map

```mermaid
flowchart TD
    M["New turn: message, conversation<br/>and any explicit reference"] --> B{"Reply linked to<br/>a saved clarification?"}
    B -->|No| I["Resolve the message<br/>Use relevant memory where needed"]
    B -->|Yes| S["Load saved interpretation<br/>question and resume point"]
    S --> C["Interpret the answer against saved state<br/>Update only what it settles or changes"]
    I --> G["Find and compare candidate goals<br/>Prefer this conversation, allow others"]
    G --> T{"Which work does it concern?"}
    T -->|Existing goal| L["Link to goal and load<br/>its requirements and progress"]
    L --> R["Resolve again with goal context<br/>Keep the first pass's findings"]
    T -->|New work| N["Form new goal from first resolution<br/>No goal-context pass"]
    R --> A{"Material ambiguity or<br/>missing user decision?"}
    N --> A
    T -->|Still cannot identify task| Q["Save the unresolved point<br/>Ask a focused clarification"]
    A -->|Yes| Q
    A -->|No| H["Retain the understood request<br/>Continue to feasibility investigation"]
    Q --> W["Wait with the interpretation<br/>and supporting context retained"]
    W -.->|Another user message starts a new turn| M
    C -->|Requirement answered| A
    C -->|Choice between retained goals answered| T
    C -->|Different task now intended| G
    C -->|Still unresolved| Q
```

The diagram shows responsibilities and the information they depend on. It does not prescribe a separate model or model call per box. Every incoming message enters at the top, but the entry can route an answer to saved work instead of repeating initial resolution. The second resolution pass is conditional on an existing goal supplying context. The clarification return arrows resume the relevant decision; they do not require repeating completed searches.

A valid explicit goal reference identifies the target directly and skips candidate searching. Its content can inform resolution without an artificial delay until a later box. An answer explicitly tied to a saved clarification uses the continuation described below. These shortcuts preserve the same responsibilities without requiring redundant work.

## Conversation as immediate context

A conversation carries the immediate context of an ongoing exchange with the assistant. In this sense it can serve as short-term conversational memory. This proposal does not add a separate short-term memory subsystem.

The recent discussion helps explain expressions such as “the second option,” “that booking” or “make it Sunday.” The assistant needs that context when identifying the task, not only after it has chosen a goal. The working proposal supplies a bounded recent exchange, including the assistant's questions and presented options, with access to relevant earlier records when the recent exchange is insufficient. The exact window and what starts or ends a conversation remain design questions. A time-based conversation lifecycle has not been selected.

Goals describe retained work that can outlive an exchange. Starting a new conversation changes the immediate context; it does not by itself establish that the user is starting new work.

## First resolution: conversation and memory

The first pass should produce a working interpretation of the message before selecting a goal. Its inputs and retrieval routes have different jobs:

| Input or operation | What it contributes | Example |
| --- | --- | --- |
| Original message | The user's actual words, kept alongside any interpretation. | “The usual campsite, but the weekend after.” |
| Recent conversation | Immediate references, questions, options and corrections. | Which weekend the assistant just proposed. |
| Current time and local timezone/date | A basis for relative time expressions. | Interpreting “tomorrow” in the user's time context. |
| Already supplied relevant memory | Preferences and history available without another lookup. | A previously retrieved camping preference. |
| Targeted memory search | Additional records needed to understand a reference or requirement. | Which campsite earlier trips describe as usual. |

**Use semantic search when the missing context is best expressed by meaning.** The interpreter forms a query from the message and what the conversation has already resolved. It should search for the camping history that “usual” refers to, rather than submit an isolated “the other one” and expect the memory store to infer the preceding exchange.

Use direct record lookup when a reference is known, and structured filters when supported dates, people or topics help narrow the search. A mention of when a trip happened must not automatically become a filter for when it was discussed. Semantic similarity retrieves possible evidence; the interpreter still checks whether each record applies and what it supports. The exact search implementation and query format remain contract choices.

Retrieval is selective. “The second option” can be resolved entirely from the preceding exchange if both options are present. A simple self-contained question needs no compulsory memory search. A relevant fact already supplied need not be fetched again. An incomplete or failed lookup stays an information gap; it must not become an invented preference or a claim that no history exists.

The output is a working interpretation: the request's apparent purpose, resolved references, requirements already expressed, their supporting sources, and what remains unresolved. It need not invent answers to unknowns. Some may be resolved by the goal's context in the next stages, so do not ask the user merely because this first pass has not yet settled everything.

This is resolution of meaning. Looking up whether the campsite is currently available or whether its forecast is dry remains feasibility investigation after the request is understood. Earlier reads still follow their applicable permissions.

## Link the resolved message to a goal

The linkage step uses the original message, its working interpretation and the evidence that resolved its references. It should not discard that work and ask an association model to start again from the raw message alone.

The proposed mechanics are:

1. **Resolve an explicit goal or question reference when supplied.** Load the stored target rather than searching for a record already identified.
2. **Retrieve plausible goals using the resolved request.** Include goals associated with this conversation and allow relevant goals from other conversations. The working proposal combines semantic matching of the requested work with known identifiers and applicable structured details. An index may help find candidates, but each candidate must resolve to an authoritative stored goal.
3. **Compare the request with the candidates.** Give the interpreter or association stage each candidate's outcome, distinguishing requirements, status and a compact account of progress. Judge whether the message continues that work, revises it, asks about its result, requests an additional action, or starts something unrelated.
4. **Select an existing goal, form a new one, or retain an unresolved choice.** Code verifies the selected reference. The semantic relationship is a model judgment; a search score alone does not decide it.

**Give preference to goals associated with the current conversation.** That preference should help with a vague continuation, without excluding a goal elsewhere that the message clearly identifies. “Continue yesterday's campsite booking” must remain resolvable in a new conversation. Conversely, two requests about camping are not necessarily the same task: “book another pitch” differs from “finish that booking.” Closed goals may help interpret references to completed results without turning every new request about those results into reopening the old task.

No suitable local goal is not proof that the task is new. A failed or truncated wider lookup is also not proof. When the user clearly refers to prior work that cannot be identified, preserve that uncertainty and explain what is needed. Inspect distinguishing candidate context where useful before asking the user to choose between plausible goals.

The link identifies the task being interpreted; it does not authorize an action or immediately rewrite that goal's requirements. If fuller goal context shows the match was mistaken, revisit the affected linkage before committing the interpretation. The exact ranking, search trigger, candidate allowance and whether separate Continue and Associate answers remain useful are still design choices. The existing eight-candidate limit is not implicitly carried forward.

## Second resolution: add the existing goal's context

For an existing goal, bring its context into the working interpretation:

| Goal context | What the second pass resolves |
| --- | --- |
| Current outcome, constraints, conditions and success criteria | How the new message changes or preserves what was already requested. |
| Relevant prior decisions and unresolved questions | Whether the apparent missing detail was already settled or deliberately left open. |
| Evidence and its applicability | What can be reused, what the new message changes, and what later needs rechecking. |
| Completed, pending and uncertain actions | Whether the user is continuing work, modifying a real result, or asking for an additional action. |

Reuse the first pass's findings. For example, it may already have resolved “Sunday” to a date; the goal can now establish that this means changing the checkout date while retaining the spending limit, or expose a conflict with a booking already made. Retrieve more memory only if the newly supplied goal context exposes a specific unresolved reference. Do not repeat the same search simply because this is another pass.

**A new goal skips this second resolution pass.** Its initial context is the understanding just formed; recording that as a goal adds no independent information. It goes directly to the check for remaining ambiguity or missing user decisions. This does not skip the need for adequate requirements, and does not prevent a clarification if the first resolution still leaves a material gap.

After the second pass, an existing goal has a proposed updated interpretation. After the first pass and linkage, a new goal has a proposed initial interpretation. Both reach the same clarification check.

## Record the meaning

| Part of the interpretation | Meaning | Campsite example |
| --- | --- | --- |
| Outcome | The result being sought. | A reservation for the intended campsite and stay. |
| Constraints | Bounds on an acceptable way to achieve it. | Relevant spending, party and booking requirements. |
| Conditions | What must hold for the action to be appropriate. | Book only if the agreed dry-weather condition holds. |
| Success criteria | What evidence would establish completion. | A confirmed reservation matching the requested stay and requirements. |

Retain where requirements came from: the user's words, relevant evidence or preferences, or an assistant inference. A remembered spending preference can inform the task when applicable; this does not settle a blanket rule that every remembered preference always becomes a binding constraint.

The original message remains distinct from the understood objective. When only a date changes, carry forward the unaffected requirements and their grounds. The completed interpretation belongs with the goal so later planning and verification can use it. A prose reply that mentions a preference is not a substitute for recording a requirement that subsequent decisions must honor.

## Clarify and continue from the unresolved point

Use relevant context and available evidence before asking the user to supply something the assistant can already establish. Ask when unresolved meaning would materially change the selected task, the requested outcome, the acceptable actions or the completion criteria.

An inference is not automatically a reason to ask. “Next weekend” may have a sufficiently clear interpretation in context. Conversely, finding two plausible campsite bookings is a reason to ask even if one belongs to this conversation.

Clarification also covers a **missing decision**, not only two meanings of the same words. The user may not yet have decided which nights to stay or what booking terms are acceptable. Ask when that missing choice materially affects the requested work. An unknown forecast is a world fact for investigation, not a user decision to demand at this point.

Ask after making useful use of the available conversation, memory and goal context. If the task itself still cannot be identified, clarification necessarily precedes linking it; the assistant should not guess a goal just to have somewhere to store a question.

### What survives the pause

Retain the work needed to resume: the original request and follow-ups, the current working interpretation, resolved references and their grounds, relevant retrieved evidence, the selected goal and its revision when known, the exact unresolved question, and the point to resume. If goal choice is still unresolved, retain the candidate references and distinguishing context without attaching the message to an arbitrary goal. These are semantic requirements for the existing task/turn persistence design to accommodate, not a new store prescribed by this page.

The saved point is **data describing unfinished work**, not a suspended model call or a line of code waiting to continue. The current turn saves that state, returns its question and finishes. The next turn reconstructs only the context needed to continue from those records. The state needs to survive a process restart; preserving an in-memory object until the next message is insufficient.

An illustrative saved state for a campsite request could contain:

| Retained item | Example |
| --- | --- |
| Goal and version used | The selected campsite-booking goal and the revision read during resolution. |
| Settled understanding | The chosen campsite, arrival date and applicable spending limit. |
| Supporting context | The records and conversation references that established those details. |
| Unresolved requirement | Length of stay. |
| Question asked | “How many nights would you like to stay?” |
| Resume point | Apply the stay-length answer, then check whether requirements are sufficiently resolved. |

These are illustrative contents, not proposed field names or a finalized schema. Persistence must retain the unresolved state before presenting it as something the user can return to. The exact storage ownership, update rules and behavior if saving fails remain part of the implementation contract to design.

### Every turn starts at the entry, not from scratch

There is an entry decision before the full resolution path: does this message answer a retained clarification? An explicit question reference makes that connection directly. Otherwise, consider the message, the relevant recent exchange and outstanding questions to establish whether it is an answer. This can require a small interpretation step; it does not inherently require rerunning memory retrieval and goal selection for the original request.

If the answer is linked, load its saved state and current goal version, then resume the recorded decision. If it is a different request, follow ordinary resolution and leave the earlier work waiting. If it could answer several questions, clarify the connection rather than updating whichever task was most recent. Starting a fresh turn is therefore compatible with continuing a partially resolved request.

### How the answer is used

Bind the answer to its outstanding question, directly through a reference where available or through enough conversational interpretation to establish which question it answers. Do not treat every later message as an answer: a topic change leaves the paused work available to return to.

Interpret the answer against the saved question and working understanding, apply it to the affected requirement or goal choice, then check whether anything material remains unresolved. This is a focused continuation, not a fresh semantic search over the entire original request and not another full goal-selection cycle.

Receiving an answer is not the same as resolving the question. Preserve what the answer establishes, even if it leaves some of the requirement open, and keep the unresolved part explicit.

| Answer or intervening change | Resume behavior |
| --- | --- |
| “Two nights,” answering the length-of-stay question | Update the stay requirement, retain the campsite and other settled requirements, then check for remaining gaps. |
| “The Riverside booking,” answering which task | Resolve the retained candidate choice, then load that goal's context and perform its second resolution pass. |
| “Actually, a different trip” | Reopen the affected interpretation and linkage; keep unrelated findings that still apply. |
| A goal changed while the question was waiting | Read the current goal and reconcile the changed parts before applying the answer. |
| A retained finding became stale or the answer changed its applicability | Mark or reassess the affected finding and dependent decisions; retain unaffected work. |

### If the answer does not clarify

Yes: if a material user decision is still missing, the affected work remains waiting. Update the retained state with any partial information, ask a more useful follow-up or explain what decision is needed, then end the turn again. Do not erase the settled interpretation or mark a requirement resolved just because a reply arrived.

For example, after “How many nights?”, “A few” still may not establish a booking duration. The assistant can ask, “Would you like two nights or three, or a different length?” The campsite and spending limit stay resolved. “Two nights” on the next turn fills that remaining requirement and proceeds to the readiness check without retrieving the campsite again.

If the user says “I don't know,” offer help deciding where useful rather than repeat the same wording. If they move to another topic, leave this work paused. Each further question is another user interaction; the assistant does not loop internally waiting for clarification or retry the question automatically. Silence and an unhelpful answer do not supply the missing choice. Any expiration or retention behavior must preserve an honest account of what was and was not resolved.

Preserving progress does not require freezing the world at the question's timestamp. Goal versions, evidence applicability and authority must be checked where their contracts require it. An ordinary clarification should incur only the work needed to apply its answer; materially changed input can legitimately reopen an earlier decision. Exact checkpoint fields, retention, version handling and question routing remain to be specified.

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
| An explicit answer to a stored goal question | Apply it to the saved working interpretation and resume at the unresolved point. |
| “Make it Sunday” changes only the stay dates | Keep unaffected constraints and account for any already completed reservation. |
| Relevant campsite history is absent from the recent exchange | Form a contextual memory query, inspect the returned evidence, and preserve its source in the interpretation. |
| An existing goal supplies a previously agreed spending limit | The second resolution pass incorporates that requirement without repeating the first pass's memory reads. |
| A self-contained new request has no existing goal | Skip the goal-context resolution pass; still check for material missing decisions. |
| An ordinary clarification answers a single missing requirement | Preserve resolved references and completed lookups; no full restart of resolution or goal search. |
| The clarification changes which task the user means | Revisit the affected goal linkage rather than applying the answer to the wrong goal. |
| “A few,” answering how many nights to book | Preserve the partial answer, ask for the material missing detail and wait again with the settled context intact. |
| A process restart occurs while waiting for the answer | Reconstruct the continuation from retained records, without relying on a still-running model call. |
| A reply could answer two outstanding questions | Resolve which question it concerns before applying it to either saved interpretation. |

These are proposed review cases, not reports of passing tests.

## Decisions still open

The working proposal now specifies the responsibilities of conversation context, selective memory retrieval, goal matching, the additional pass for an existing goal and clarification continuation. The concrete contracts still need to decide:

- Exact context windows, projections and source references supplied to each pass.
- Search/index mechanisms, structured-filter semantics, ranking and retrieval triggers for memory and goals.
- Effort bounds and what ends an unproductive interpretation/retrieval cycle.
- Persistent clarification state, questions raised before goal selection, answer routing and version checks when work resumes.
- How these responsibilities fit into existing model calls, stores and attempt records; no mandatory call is added merely because a new goal was recorded.
- Whether conversation activity is delimited by user action, time or another rule.

These choices need concrete contracts and validation before the proposal is represented as implemented behavior.

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Understanding the request](https://github.com/leonapivato/ai-assistant/wiki/Understanding-the-request) | The current implementation: goal selection before the planner receives richer context and evidence. |

<details>
<summary>Design sources and implementation boundary</summary>

Prepared during the owner's Phase 1 review on 2026-09-17. The owner adopted retrieval of goals across conversations with preference for this conversation. The subsequent discussion proposed using conversation and evidence to interpret the incoming message before selecting a goal. The owner requested a separate page containing this proposed design, with the original page reserved for the current implementation.

The next refinement requested the mechanics of initial resolution and goal linkage, a further resolution pass only when an existing goal supplies new context, and clarification that resumes retained work instead of restarting resolution. The selective semantic/structured retrieval and saved-continuation behavior above are the working design proposed in response. They are not ratified schemas or an implemented search pipeline. The new-goal branch deliberately skips the second pass, while a changed answer can reopen only the affected earlier decisions.

The clarification refinement distinguishes a new turn's entry from a full restart of resolution. It proposes durable saved interpretation state, entry routing for answers and a return to waiting when an answer leaves a material gap. These behaviors require contract and implementation work; the existing question store and turn entry do not by themselves demonstrate this continuation model.

The six-phase requirements and campsite walkthrough originate in [#2255](https://github.com/leonapivato/ai-assistant/issues/2255). Its later owner rulings inform the distinction between continuing an unfinished task, requesting a change to a completed booking and abandoning work.

The proposal changes the boundary established by [ADR-0250](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/docs/adr/0250-a-turn-finds-its-goal-before-it-plans-and-a-material-ambiguity-becomes-one-durable-question-bound-to-that-goal.md) §§2–4 and §13: conversation-scoped candidates, a restricted association input and explicit-reference-only cross-conversation resumption. The existing planner takes an already selected goal under [ADR-0249](https://github.com/leonapivato/ai-assistant/blob/ec0a23d4e46b0578032460441dc09b2a1d0acab9/docs/adr/0249-the-goal-carries-its-interpretation-the-attempt-carries-the-phase-and-the-planner-returns-its-understanding.md) §7. The proposed interpretation stage therefore needs an explicit contract decision rather than assuming the existing planner already accepts an unassociated request.

Code and tests cited on the implementation page establish the earlier behavior at [ec0a23d4](https://github.com/leonapivato/ai-assistant/commit/ec0a23d4e46b0578032460441dc09b2a1d0acab9). They do not establish this proposal. This page creates no application code change and claims no live demonstration or passing acceptance result for the new design.

</details>
