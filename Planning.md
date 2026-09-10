[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → **Planning**

**How does the hub turn a request into a plan, gather missing information, and decide when to hand the plan to Execution?**

The planner proposes work from the request, available context, and capabilities advertised by the hub. Orchestration—the code coordinating the hub's work—services its requests for evidence and decides whether another planning pass is allowed. The output is a **final plan for this turn**, which may contain several steps or propose no tool work.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJydVN1P2zAQ_1dO5mWT2lXQFlg0MaEB0wRiBSbE1vBwiS-NRWJ79qW0Av73yUmTULan5c338fu4s_MkUiNJRCIrzGOao2P4cRJrAIBv81hc0--KPANqCanRTCuOxT0Mh0dw21T5Klk4tDnMLuaxmBWotdKLWNw36fDd1kAoAeWSHCtPElK0mKhC8Ro0luQ_JW50lDlTAucEbEwBjhbKs1u3hLMecdZSkQPrjDWePCDYAnUNFOQay8poDDgowTVGWqyrp42kTZzk51i89ARXoer5J_lnOO6jndfTYOkrck4OaKkk6ZS2LIfvuOUocQ0JgSe3VGnD1MNfz2Nx02R6MbXmvwCva-nn81icE9mOuHNcGzUVp6bcVkNa9ofzGuWkFrdUXhkdNitVmJbvsApVKvbgkZXP1NvxnLT6I0Bt6jHYzebBovfP7e3oiy8NZJWrS92G9xnO5rE4U2FJoR0y44Bz5YEr1yzyFzkDxkFpHIFnsn7L2PEGOoKHeiIr5bnWUGBAf7vPS9MFu5Gc1eO4m8fii9GsdBVuH5yuKK3CRGq6pjItVPoAM4hFzmx9NBotFOdV8iE15aggo9GqJbIZoRqi98ozah49qgc1Cnd1uCBNDhtQiMV3SxpCAvoEvLMFppSbQpJ7H4vXxHf_Q9z52OGchiXanjq8M2rTUKc2L5rXBcEMMlUU0Y5MCDMaeHbmgaKdven-mJJBagrjop3dg73pdPK67a5tS7OUDrq23X0cT7Brm0zHe3KL7aLp00b3XPuTg8lhsjkOH5XkPNqzqzYg0efoHK6jKUxfg53e_gPs4wTHyeE_e8VAlORKVFJET4JzKsMPUVKGVcHiZSCwYnOz1qmI2FU0EJWVyHSicOGwbIIvfwAQFLjS)

```mermaid
flowchart TD
    I["Request and context"] --> V
    subgraph PL["Planning"]
        V["Read advertised capability names<br/>from the tool registry"] --> P
        P["Planner proposes a plan<br/>and optional read request"] --> Q{"Read requested?"}
        Q -->|Yes| A
        subgraph EV["Gather evidence"]
            A{"Read may be serviced?"} -->|Yes| R["Service requested read"]
            R --> K["Keep evidence<br/>and read outcome"]
        end
        K --> D{"Revision conditions<br/>and limits satisfied?"}
        D -->|Yes: another planning pass| V
        D -->|No further revision| F["Final plan for this turn<br/>Zero or more steps"]
        A -->|No: keep existing plan| F
        Q -->|No| F
    end
    F --> X["Continue to Execution"]

    click P "https://github.com/leonapivato/ai-assistant/wiki/Plan-generation" "Open Plan generation (placeholder)"
    click X "https://github.com/leonapivato/ai-assistant/wiki/Execution#the-map" "Open the execution map"
    style P fill:#dbeafe,stroke:#2563eb,color:#172554
    style X fill:#dcfce7,stroke:#16a34a,color:#14532d
    style PL fill:none,stroke:#64748b,stroke-width:2px,stroke-dasharray:5 5
    style EV fill:none,stroke:#94a3b8,stroke-dasharray:5 5
```

**Continue to [Execution → the map](https://github.com/leonapivato/ai-assistant/wiki/Execution#the-map)** with the final plan, including a plan with no steps. That page explains both carrying out work and the zero-step path to a reply.

Read downward; the return arrow refreshes the advertised capabilities before another call to the planner. The dotted boxes group work coordinated inside the hub. A proposal can contain both steps and a read request, so asking for evidence does not discard the proposed steps. **The revision decision comes after read servicing.** Access and disclosure checks happen before the read they govern; a read that is refused or cannot complete provides no basis for revision.

## How does the planner know what it can propose?

**The hub supplies the assistant's advertised capabilities.** Before each planning call, including a revision, orchestration reads the capability names from the tool registry and passes them into the planner with the request and context. Execution selects tools from that same registry. The planner does not discover tools for itself.

The planner is instructed to propose steps using those names. For the campsite example, booking and calendar work need corresponding advertised capabilities. The model's general knowledge of how reservations work does not give the assistant a booking capability. If the request needs an act that no advertised capability can perform, the planner should propose no steps and explain what the assistant cannot do. It can also propose no steps when the available information is sufficient to answer.

**An advertised capability is not a promise that a particular call can run.** The capability input contains names, not full tool definitions, argument schemas, or risk and cost information. Execution still has to find a suitable tool, validate the proposed arguments, and determine permission. A model can also produce an unsupported proposal despite its instructions; if selection cannot resolve it to a capable tool, that work does not run and the outcome must say so.

This list is the vocabulary for plan steps. The planner's supported read requests use the separate evidence-gathering path shown in the map.

## How it works

**The proposal names capabilities and parameters.** It describes what needs doing without selecting a concrete tool or authorizing a call.

**Evidence gathering can change the proposal.** Supported reads may retrieve information from the owner's records, files, or a permitted search. Orchestration services the requested read under its applicable rules; it does not invent a broader search when that read fails. A permitted revision produces a new plan with its own identity and a reference to the plan it replaces.

**Reads and plan steps can both gather information.** Their difference is how the hub handles them: a read request supplies evidence for planning or answering, while a plan step goes through the [execution path](https://github.com/leonapivato/ai-assistant/wiki/Execution#the-map). Reading may disclose information to a service and still needs the applicable authorization.

**Clarification can span conversational turns.** Asking “How far are you willing to travel?” helps establish the goal. The user's answer becomes context for a later turn; it is not the read-servicing return arrow shown here. Asking “May I make this booking?” concerns permission for a particular call and belongs to Execution.

## When does the planner get another pass?

The revision decision combines the following conditions; the diagram groups them rather than prescribing an order for reporting why revision stopped.

- The read was permitted, serviced, and completed.
- It contributed a record not already supplied to the planner, or completed a structured search of the owner's records that returned no records at all.
- The operation permits revision, and both its planning-count limit and time budget allow another pass.

An empty structured read is evidence about that specific search, not proof that the real-world information does not exist. Failed reads, partial reads, and reads whose records were all duplicates do not qualify. An empty web search does not receive the structured-read exception.

The governing rule allows **one revision per turn**. A read requested by that revised plan can still supply evidence for the reply, but it cannot trigger a third planning pass. The time budget governs whether another pass may start; it does not cancel a planning call already in progress. Exact operation budgets are recorded in the sources below.

## What passes to Execution?

**The final plan is the plan being used for this turn.** It may be the first proposal or its revision. It need not have been revised using the last read's evidence: that evidence remains available for the reply even when another planning pass is disallowed. Stopping revision does not establish that the user's goal is complete or that an action is safe to run.

Orchestration handles the final plan as described on Execution: a plan with steps enters selection and permission checks; a zero-step plan is saved with its reason and proceeds to a reply without starting an execution. The plan is neither approval nor a record of completed work. How execution results should trigger a replacement plan is a separate boundary under [design note #2202](https://github.com/leonapivato/ai-assistant/issues/2202); the read-revision loop above does not authorize it.

## Example

For the meteor-shower outing, zoom into one booking request:

> Reserve the campsite we used last summer for September 19–20, 2026, for two people.

These are **illustrative artifacts, not a captured run**. Assume the registry advertises `reserve_campsite`, and the booking tool requires `campsite_id`, `arrival`, `departure`, and `party_size`. That capability name and parameter contract are fictional; the planner-response and `ActionPlan` fields below follow the system's formats. The contract is shown here for the reader; the planner's capability input still contains names only.

### 1. First proposal and read request

The dates and party size are in the request, but the campsite identifier is not in the supplied context. One possible model response is:

```json
{
  "rationale": "Look up last summer's campsite before attempting the booking.",
  "steps": [
    {
      "intent": "Reserve the campsite from last summer",
      "capability": "reserve_campsite",
      "parameters": {
        "arrival": "2026-09-19",
        "departure": "2026-09-20",
        "party_size": 2
      }
    }
  ],
  "read_request": {
    "query": "Which campsite did we use last summer?"
  }
}
```

This is the map's **“Planner proposes a plan and optional read request”**: both appear in one response. The read asks about the owner's stored memories; it is not a booking step or a web search. The planner adapter turns the response into a plan, called `plan-1` here.

The proposed booking is still missing a required argument. If it reaches Execution unchanged, argument validation must prevent the call under the illustrative tool contract above. A read request is not a condition that automatically makes a proposal safe to execute.

### 2. Evidence returned

Suppose the permitted read completes and supplies this previously unseen memory excerpt:

> Previous reservation: Pine Ridge Campground. Campsite identifier: PR-07.

This is a readable excerpt, not a complete memory-record object. It identifies the previous campsite; it does not establish availability for the new dates or confirm a new reservation.

With new evidence and room within the revision limits, orchestration refreshes the capability list and calls the planner again. If no revision were allowed, the first plan would remain final; the missing argument would still need to be handled.

### 3. Final plan handed to Execution

The revised proposal includes the campsite identifier and requests no further read. After the planner adapter builds the plan and orchestration links it to its predecessor, the `ActionPlan` looks like this:

```json
{
  "id": "plan-2",
  "goal_id": "goal-outing",
  "created_at": "2026-09-10T16:00:08Z",
  "supersedes": "plan-1",
  "rationale": "The stored reservation identifies the requested campsite.",
  "steps": [
    {
      "id": "step-2-1",
      "intent": "Reserve the campsite from last summer",
      "capability": "reserve_campsite",
      "parameters": {
        "campsite_id": "PR-07",
        "arrival": "2026-09-19",
        "departure": "2026-09-20",
        "party_size": 2
      }
    }
  ],
  "read_request": null
}
```

The added `campsite_id` is the evidence's effect on the proposal. Code assigns the plan and step identifiers and timestamp; orchestration sets `supersedes`. Those values are not authored by the model. The goal stays the same, and the earlier plan remains part of the decision history.

This artifact proposes a reservation. It contains no selected tool, permission decision, or successful booking result. Those belong to [Execution](https://github.com/leonapivato/ai-assistant/wiki/Execution#the-map).

Adding the confirmed booking to the calendar extends the example into [dependent work](https://github.com/leonapivato/ai-assistant/wiki/Execution#example). Its output-reference contract remains an open design detail, so the JSON above does not invent a way to encode that dependency.

## Explore deeper

| Page | What you’ll understand |
| --- | --- |
| [Plan generation](https://github.com/leonapivato/ai-assistant/wiki/Plan-generation) | Placeholder for how the planner produces a structured proposal. |

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Execution](https://github.com/leonapivato/ai-assistant/wiki/Execution) | What happens to the final plan, including permissions and progress through its steps. |
| [Request lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle) | How questions and answers cross between the user, client, and hub across turns. |

<details>
<summary>Sources and verification</summary>

Implementation and governing clauses inspected at [4e150836](https://github.com/leonapivato/ai-assistant/commit/4e150836f0a3b95352d36ce98bd41b123aecfef9), on 2026-09-10. This is a source review, not an end-to-end workflow test.

- **Capability awareness:** [ADR-0211](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0211-the-planner-is-told-which-capabilities-exist-and-an-act-nothing-advertises-is-declined.md) §§1, 3–7 supplies the registry's names before each planning call and preserves selection's handling of unsupported names. Checked against [capability projection](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/tools/registry.py), [orchestration's planning call](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/loop.py), [planner prompt](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/planning/planner.py), and [shared registry wiring](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/app/composition.py). The projection is sorted, deduplicated capability names, not tool definitions or argument schemas. No post-parse membership filter is added: a name still reaches the alias and tool-selection path. Advertising a capability grants no permission.
- **Proposal and evidence:** [ADR-0014](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0014-planning-model.md) §2, [ADR-0047](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0047-the-model-backed-planner.md), [ADR-0176](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0176-a-planner-may-decline-to-name-a-capability-and-the-decline-is-asserted-rather-than-empty.md), [ADR-0211](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0211-the-planner-is-told-which-capabilities-exist-and-an-act-nothing-advertises-is-declined.md), and [ADR-0226](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0226-the-planner-names-one-more-read-beside-its-plan-and-the-loop-services-it-into-the-supply.md). Checked against [planner](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/planning/planner.py), [orchestration loop](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/loop.py), and [read servicing](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/reads.py).
- **Revision and handoff:** [ADR-0228](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0228-a-serviced-read-may-revise-the-plan-once-and-the-turn-stops-looking-at-a-bound-or-a-deadline.md) §§2–5, with [ADR-0240](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0240-the-planner-asks-by-window-and-label-and-an-empty-structured-read-sends-it-back-to-plan.md) §6's empty-structured-read exception and [ADR-0242](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0242-the-act-that-trusts-a-destination-has-its-own-surface-and-a-search-that-did-not-happen-is-explained-in-the-reply.md)'s search-not-serviced reporting supersession. Checked against `LearningLoop.respond`, `_stop_reason`, and the [engine](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/engine.py). The last plan and accumulated evidence leave planning together; evidence can inform the reply without causing another plan. The engine persists every plan produced before starting execution.
- **Operation budgets:** [ADR-0228](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0228-a-serviced-read-may-revise-the-plan-once-and-the-turn-stops-looking-at-a-bound-or-a-deadline.md) §§3–4 permits at most two planner calls, with a 20-second planning-start budget from loop entry for `converse` and `converse_streaming`. `converse_spoken` declares no revision budget. The limit check follows servicing and requires elapsed time strictly below the budget.
- **Read authorization and reporting:** [ADR-0231](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0231-the-planner-asks-for-a-search-the-turns-own-words-compose-it-and-the-results-come-back-as-records.md), including its supersessions in [ADR-0235](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0235-the-establishing-act-rides-an-answer-to-a-confirmation-live-or-recorded-and-a-refused-search-reaches-the-user-as-history-and-not-as-work.md), [ADR-0238](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0238-a-destination-the-user-chose-may-be-told-what-the-turn-knows-and-the-searching-that-follows-runs-under-a-per-conversation-budget.md), [ADR-0241](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0241-the-search-seam-is-handed-the-deadline-it-runs-under-and-an-expiry-is-an-outcome-of-its-own.md), and [ADR-0242](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0242-the-act-that-trusts-a-destination-has-its-own-surface-and-a-search-that-did-not-happen-is-explained-in-the-reply.md). Search servicing needs recorded authorization; its servicer does not itself park for user approval. Checked against [read servicing](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/reads.py) and [reply composition](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/composing.py).
- **No-tool-work replies:** [ADR-0170](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0170-a-reply-is-not-a-tool-the-turn-composes-its-answer-and-the-outcome-carries-it.md) §§5–6 and [ADR-0176](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0176-a-planner-may-decline-to-name-a-capability-and-the-decline-is-asserted-rather-than-empty.md). The absence of proposed tool work is not proof that the user's goal was satisfied. The map's handoff is a reading route to the Execution page; it does not start an execution for a zero-step plan. ADR-0176 §6 requires saving that plan and composing the turn without a step outcome.

- **Example artifacts:** The two JSON blocks distinguish a model response from the built `ActionPlan`. Field structure was checked against [planner conversion](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/planning/planner.py), [core plan and read types](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/core/types.py), and [orchestration's revision stamping](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/loop.py), under ADR-0014 §2, ADR-0226 §4, and ADR-0228 §5. [ADR-0145](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0145-arguments-are-checked-before-anyone-is-asked-and-one-dialect-is-read.md) §§1, 4 and the [step runner](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/runner.py) ground the rejection of missing required arguments. The booking capability, its parameter contract, returned memory, identifiers, and timestamp are illustrative. JSON syntax was checked; this is not a captured planner run, booking integration, or dependent-workflow test.

The diagram groups read authorization and servicing for explanation; it is not a list of every read-kind check. The detailed multi-step dependency and fallback contracts remain with [#2171](https://github.com/leonapivato/ai-assistant/issues/2171), [#2172](https://github.com/leonapivato/ai-assistant/issues/2172), and [design note #2202](https://github.com/leonapivato/ai-assistant/issues/2202).

</details>
