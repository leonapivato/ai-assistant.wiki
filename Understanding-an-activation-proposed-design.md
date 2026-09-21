[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Request lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle) → [Task lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Task-lifecycle) → **Understanding an activation — proposed design**

**What does this input mean in its available context?**

Phase 1 interprets an activation using the incoming input and automatically supplied short-term context. It preserves meaning, relationships, grounding, and uncertainty for subsequent processing. Its understanding is provisional: later processing may refine it or disagree when new information becomes available.

An **activation** is one admitted input and the processing it starts. An **episode** records that activation after its processing ends. A channel is the medium and local setting through which the input arrives; it need not be a conversation or provide history. Ongoing work can span activations and channels.

Phase 1 understands expressed intent without deciding what work to undertake. It does not establish an activation objective, completion criteria, an action plan, or permission to act. The distinction between an overarching goal and work appropriate to this activation remains important, but deciding that work belongs to subsequent processing.

## The map

```mermaid
flowchart TD
    I["Incoming input<br/>and source information"] --> C["Assemble available context"]
    H["Recent channel context<br/>optional; supplied by the channel"] --> C
    E["Recent assistant episodes<br/>across channels"] --> C
    C --> U["Understand the activation"]
    U --> R["Provisional understanding<br/>with grounding and uncertainty"]
    R --> L["Subsequent processing<br/>decides what to do"]
    L -. "New information may revise understanding" .-> R
    R -. "Preserve meaningful versions" .-> P["Episode record<br/>after processing ends"]
    L --> P
```

The diagram defines the Phase 1 boundary, not a fixed remainder of the lifecycle. The responsibilities, order, names, and number of later phases remain open. The revision arrow does not require restarting the whole activation or making a separate model call for every responsibility.

## Two sources of short-term context

The incoming input and its source information are always the subject of interpretation. The two agreed short-term memory categories supply its immediate context:

| Category | Contents and responsibility |
| --- | --- |
| **Recent channel context** | Recent activity local to the originating channel, supplied reliably by that channel under its contract. A conversation can supply recent turns; a Slack channel could supply recent messages; a live camera channel could supply preceding seconds. A channel can supply no history. |
| **Recent assistant episodes** | A bounded window of recent assistant experiences, assembled automatically across channels. This supplies continuity that is not owned by the current channel. |

Slack and camera examples explain the abstraction; this milestone does not introduce those integrations or design video processing. The channel's responsibility to supply context is a contract responsibility, not a requirement that each client maintain its own database. Existing hub-owned conversation history can be used by its adapter.

Context must retain enough attribution and ordering to distinguish what arrived, what the user said, what an external source reported, what the assistant previously inferred, and what actually happened. Missing or unavailable history must not be represented as proof that no earlier activity occurred. Duplication between the channel window and assistant episodes does not turn one statement into independent corroboration.

Window sizes, ordering under concurrent completion, representation, truncation, and payload limits remain contract decisions. No previous 30-episode proposal or existing retrieval limit is adopted here. The design discussion assumes these short-term windows are adequate; it does not compensate for a small window by silently searching old history.

**Long-term memory is outside Phase 1.** It performs no semantic search, historical channel tool call, or archive lookup, and does not select a retrieval method. Deliberate retrieval may occur in later processing, whose design remains open. A separate user-POV short-term memory is deferred. No automatic inventory of all unfinished work or standing interests is added as another context category.

The System 1/System 2 analogy describes a lightweight initial interpretation followed by possible deliberate work. It specifies neither a cognitive model nor a provider, number of model calls, or fixed phase count.

## Continuity requires a clear connection

Within the same channel, recent channel context can establish what a follow-up refers to; recent assistant episodes are also available. Across channels, recent assistant episodes can establish the connection. Neither shared recency nor a plausible topic match alone proves a relationship.

If the available short-term context does not establish a clear connection, leave it unresolved. For example, an isolated “Riverside” must not be attached to an old campsite clarification merely because such a question exists somewhere in storage. Do not search older discussions merely to manufacture that association. Persisting an unfinished discussion does not make a later message its answer.

Explicitly supplied references or replied-to material remain part of the actual input/channel context. They are not a licence to automatically fetch old material that was not supplied. Reference validation and any later retrieval remain distinct from pretending a referenced record's contents were read.

## What the understanding contains

These are semantic categories, not a settled field schema or a requirement to fill every category on every activation.

| Category | What is retained |
| --- | --- |
| **Meaning** | What the input communicates: requests, questions, answers, corrections, instructions, reports, or a combination. Preserve expressed intent, conditions, scope restrictions, and preferences. |
| **References** | What contextual references mean when resolvable, including relevant entities and material. |
| **Relationships** | Connections supported by the supplied context to prior exchanges or ongoing work, including whether an input answers, revises, or discusses something. No invented parent goal or exclusive story membership. |
| **Grounding** | The supplied information supporting an interpretation, distinguishing user statements, external reports, prior assistant interpretations, and current inference. |
| **Unresolved matters** | What remains uncertain, relevant competing interpretations where useful, and why the uncertainty matters to understanding the input. |

Phase 1 does not prescribe **how** to resolve uncertainty. It chooses no lookup, clarification question, next phase, or proceed/ask/defer/stop disposition. An understanding can be useful while incomplete. Subsequent processing decides what to do with it.

A statement such as “compare these, don't book” must retain both the request and the restriction. That is understanding the user's meaning; it is not creating a formal objective, success criteria, a booking instruction, or authorization. A report or external event does not become an instruction merely because it is relevant to ongoing work.

Grounding records support for the interpretation. It is not an exhaustive account of every influence on a model response, a transcript of internal deliberation, or proof that the model's interpretation is correct.

## How later processing uses and revises it

The handoff carries the provisional understanding together with access to the original input and relevant supporting context. An untraceable summary must not replace all source material. Later processing uses this understanding to decide the appropriate response or work; it does not assume the overarching goal is the objective of every related activation.

Later information may resolve an uncertainty, show that it does not matter, overturn a reference, or reveal ambiguity in something initially treated as clear. Revise the affected understanding and preserve unaffected parts. Reassess planned work that depended on a changed interpretation; an interpretation is never itself authority to act.

The conceptual update need not follow the existing forward-only attempt-phase cursor. How the current orchestration implements this handoff and revision path requires explicit contract design. This proposal does not freeze the later phases or introduce a recursive execution engine.

## Revision, clarification, and persistence belong together

Preserve the understanding actually handed to subsequent processing. When it meaningfully changes, preserve the previous version and what information prompted the revision. This is a record of interpretations used during processing, not every internal draft.

Capture that history with the activation's episode after processing ends. A later correction must not silently rewrite what the assistant understood during an earlier activation. Existing retention and forgetting rules still apply; historical preservation is not indefinite retention or permission to reconstruct deleted content.

If subsequent processing asks for clarification, retain the partial understanding, the unresolved matter, and the question that was actually asked. The activation can end waiting; asking the question does not prove the underlying request was fulfilled. Phase 1 itself has not selected the question or decided to ask it.

A later input begins a new activation and receives its own understanding. Where short-term context establishes continuity, it can build on earlier understanding. It may answer, partially answer, change scope, or be unrelated. The stored discussion is not an additional automatically loaded context category.

The exact record ownership, reference/version format, persistence timing during processing, cancellation/failure behavior, and restart mechanics remain contract decisions. The direction requires a durable post-processing account and preservation across pauses; it does not require a live progress view or claim crash-proof recording from activation start.

## Example: a campsite closure

The input is “Riverside is closed.” Recent context establishes that Riverside is a campsite discussed for a trip.

An illustrative understanding is:

> The user reports that Riverside campsite is closed. This relates to the camping-trip discussion. The duration of the closure is unspecified, so it is unclear whether it covers the discussed trip dates. The user has not explicitly requested a replacement.

Phase 1 has not decided to find alternatives, cancel anything, notify anyone, or complete the trip. Later processing may obtain a notice showing the closure ends before the trip. The revised understanding can then distinguish the initial uncertainty from the new information without erasing the original interpretation.

## The six implementation responsibilities

These are responsibility boundaries, not dispatched delivery slices:

1. **Context assembly:** supply the input, optional recent channel context, and recent assistant episodes with appropriate bounds and attribution.
2. **Interpretation:** produce grounded activation understanding without mandatory prior goal selection.
3. **Missing-context representation:** retain gaps in the supplied context. The earlier proposed retrieval loop is outside Phase 1; it recommends no way to fill a gap.
4. **Ambiguity and clarification continuity:** represent uncertainty and why it matters; preserve the understanding needed when later processing asks and an activation waits.
5. **Downstream handoff:** make subsequent processing consume the understanding and allow evidence-driven revisions, without prescribing the remainder of the lifecycle.
6. **Retention and inspection:** capture meaningful understanding versions and supporting references with the episode, available through existing owner inspection.

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Understanding the request](https://github.com/leonapivato/ai-assistant/wiki/Understanding-the-request) | The existing goal-first Phase 1 implementation, kept separate from this proposal. |
| [Investigating the request](https://github.com/leonapivato/ai-assistant/wiki/Investigating-the-request) | The existing investigation baseline, whose future boundary remains open. |

<details>
<summary>Sources and verification</summary>

This page records the owner's 2026-09-21 refinement: understand the activation, supply the two short-term context categories, leave resolution methods and work selection to later processing, and preserve revisable understanding. Exit tests and acceptance will be discussed separately. [The milestone](https://github.com/leonapivato/ai-assistant/milestone/4) and [scope/design record (#2544)](https://github.com/leonapivato/ai-assistant/issues/2544) are the delivery authority; this explanation is not a ratified ADR or implementation evidence.

The earlier [request-understanding proposal (#2517)](https://github.com/leonapivato/ai-assistant/issues/2517) and [retired six-phase campaign (#2255)](https://github.com/leonapivato/ai-assistant/issues/2255) remain historical inputs. Their objectives, recursive-request scope, clarification routing, context lists, and acceptance scenarios are not silently adopted. [The planning reset (#2518)](https://github.com/leonapivato/ai-assistant/issues/2518) preserved shipped code and contracts while retiring the delivery plans.

Application baseline inspected at [484f5f2c](https://github.com/leonapivato/ai-assistant/commit/484f5f2c1b5eebb6f355d3c430211d2b591c542e). [Channel contracts and processing records](https://github.com/leonapivato/ai-assistant/blob/484f5f2c1b5eebb6f355d3c430211d2b591c542e/src/ai_assistant/core/types.py) and the [engine](https://github.com/leonapivato/ai-assistant/blob/484f5f2c1b5eebb6f355d3c430211d2b591c542e/src/ai_assistant/orchestration/engine.py) provide the M35/M36 foundation; [the current loop](https://github.com/leonapivato/ai-assistant/blob/484f5f2c1b5eebb6f355d3c430211d2b591c542e/src/ai_assistant/orchestration/loop.py) still retrieves around a selected goal and receives understanding with a plan.

Contract reconciliation includes ADR-0248/0249/0250 (raw input, goal-owned interpretation, goal-first association, clarification and attempt phases), ADR-0274 (channel context), and ADR-0275 (immutable post-processing capture, inspection and automatic model-read eligibility). The new Phase 1 model call has its own recent-episode selection and representation. It need not inherit the legacy `model_eligible` flag or legacy field omissions, which preserved older conversational recall and learning behavior. Define and ratify this new model-input path within the milestone; a system-wide eligibility or observer refactor is not a prerequisite or blocker. Existing consumers can retain their behavior until separately replaced. Select content for this call's purpose while preserving actual audience, permission, source-attribution, retention and deletion rules.

[Observation across activation episodes (#2528)](https://github.com/leonapivato/ai-assistant/issues/2528) needs useful processing history, including later evidence and revisions. This Phase 1 design supplies part of that foundation; writing or delivering it alone does not declare the observer unblocked.

</details>
