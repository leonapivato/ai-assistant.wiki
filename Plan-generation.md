[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) → **Plan generation**

**How does the planner use the supplied information to produce a structured proposal?**

The hub's planner adapter prepares the model's inputs and converts its response into an `ActionPlan`. The model proposes steps, reasons, and optional reads; code supplies the plan's identity and checks its structure.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJydVFtP2zAU_itH7muyiEtBqiYmGDB4YFQwoU0NDyf2aWPVsTP7pAW1_PfJDqSd9rZXH3-38znZCOkUiYmYG7eWNXqGH5elBQC4nZXim0OTgXSW6YUzoJVWZCV9rnxxhlYBqhV51oEUSGyx0kazplCKZ8jzM5jOSnEeAjWVIdA2sO8ka2fDQMA1gaffHQUuxXMvPE3Yu4RdphuNU2QSZu48ILTetS6gGSB3CXIxK8XVC3uUDJ5C62wgiCpVp43qNWGFRitkUnCevEwN2oHnIvE8bUoRjxOOv5TirZ8-xen2F4Ut3M9K8UDceQutQTvkcW3kRAOeUP2TrCf47rbwsIn4FrUHZKam5UThqUFttV3sRB92otdxJapfmrYpyJBzcPCeTzsLcyJVoVwO-tf9ZveJo5mrFKZ1niHGjvpX3jv_93q3U-9i_x4oDrfwc1aKqXctLpApdrI3HaD3SfJmty52g0i61F-TRssl3EIpauY2TIpiobnuqk_SNYUhZ7HVK2RXoM4xBB0YLRdrvdRFZMsXZMmn1KN1jZxzTXksxpLPPUnSq_gqoRS3tu04RBdxDDtcKfad3Pyvk5hrFMvP38snlXS_OsvadgRrzXVqsH_EpJKRD_XAr4bgHubamMlIVYRzygJ7t6TJ6HB8ckRVJp1xfjI6OD0cj4_3YTcfMDmXdDrADk7w6BgH2PH46FCJTDTkG9RKTDaCa2riT0DRHDvD4i0T2LF7fLVSTNh3lImujR_NpcaFx6Y_fPsD7ABuUA)

```mermaid
flowchart TD
    I["Goal, context, evidence<br/>and advertised capabilities"] --> P["Assemble instructions<br/>and the request"]
    P --> M["Ask the model<br/>for a proposal"]
    M --> B["Extract response and build<br/>a validated ActionPlan"]
    B --> V{"Plan built?"}
    V -->|Yes| O["Return plan<br/>and optional read request"]
    V -->|No| R{"Repair attempt<br/>remaining?"}
    R -->|Yes| F["Add the invalid response<br/>and validation feedback"]
    F --> M
    R -->|No| E["Report PlanningError"]
    M -->|Provider error| X["Propagate provider error"]
    O --> H["Return to Planning"]

    click I "https://github.com/leonapivato/ai-assistant/wiki/Plan-generation#what-the-planner-receives" "Inputs to plan generation"
    click H "https://github.com/leonapivato/ai-assistant/wiki/Planning#read-requested" "Continue with the proposed plan"
    style O fill:#dbeafe,stroke:#2563eb,color:#172554
    style H fill:#dcfce7,stroke:#16a34a,color:#14532d
```

The small loop repairs an unusable response within one planner call. It gathers no new evidence. The [revision loop](https://github.com/leonapivato/ai-assistant/wiki/Plan-revision) on Planning instead calls the planner again after a read.

## What the planner receives

| Input | What it contributes |
| --- | --- |
| Goal and current context | The request, its goal details, and situational information such as time. |
| Supplied evidence | Conversation and retrieved records; on revision, the accumulated read evidence. |
| Advertised capabilities | Names from the registry that Execution also uses. |
| Shown files and empty-read facts | File labels the model may name, and qualifying structured reads that returned nothing. |

The adapter assembles instructions describing the output format and supported read requests, alongside the supplied information. **Capability names are the only tool information in that input:** they do not include tool definitions, argument schemas, risk, or cost. The model's general knowledge cannot create a capability the assistant lacks.

## What makes a usable proposal?

A step names an intent, an abstract capability, and parameters. A proposal of no steps must explicitly assert `no_capability_needed: true` and give a nonblank reason. That can mean the request needs no tool work or that no advertised capability can perform it; the reason must distinguish those cases.

Code parses the response, assigns step and plan identifiers, and validates the resulting structure. A malformed optional read is dropped and logged; usable asks can still survive. It does not force an otherwise valid plan into repair.

**Structural validity does not establish executability.** An unsupported capability can survive parsing, and a parameters object can omit an argument that a selected tool requires. [Execution](https://github.com/leonapivato/ai-assistant/wiki/Execution) resolves capabilities, validates tool arguments, and checks permission.

If the plan itself cannot be built, the adapter sends validation feedback for a bounded repair attempt. Exhausting that allowance raises `PlanningError`; provider errors propagate as provider errors. Neither is converted into a successful zero-step plan.

## Example

Consider the campsite request from [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning#example):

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

The model proposes steps and a read in one response. The read asks about the owner's stored memories; it is not a booking step or a web search. The planner adapter turns the response into a plan, called `plan-1` here.

The proposed booking is still missing a required argument. If it reaches Execution unchanged, argument validation must prevent the call under the illustrative tool contract above. A read request is not a condition that automatically makes a proposal safe to execute.

### 2. Evidence returned

Suppose the permitted read completes and supplies this previously unseen memory excerpt:

> Previous reservation: Pine Ridge Campground. Campsite identifier: PR-07.

This is a readable excerpt, not a complete memory-record object. It identifies the previous campsite; it does not establish availability for the new dates or confirm a new reservation.

With new evidence and room within the [revision limits](https://github.com/leonapivato/ai-assistant/wiki/Plan-revision), orchestration refreshes the capability list and calls the planner again. If no revision were allowed, the first plan would remain final; the missing argument would still need to be handled.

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


## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) | How the optional read request supplies evidence. |
| [Plan revision](https://github.com/leonapivato/ai-assistant/wiki/Plan-revision) | How a second proposal replaces the first. |
| [Execution](https://github.com/leonapivato/ai-assistant/wiki/Execution) | How proposed steps reach selection and permission checks. |

<details>
<summary>Sources and verification</summary>

Implementation and governing clauses inspected at [4e150836](https://github.com/leonapivato/ai-assistant/commit/4e150836f0a3b95352d36ce98bd41b123aecfef9), on 2026-09-10. This is a source review, not an end-to-end workflow test.

- **Generation and repair:** [ADR-0047](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0047-the-model-backed-planner.md) §§2–6, with [ADR-0071](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0071-strengthen-the-planner-envelope-extraction.md)'s extraction replacement and [ADR-0176](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0176-a-planner-may-decline-to-name-a-capability-and-the-decline-is-asserted-rather-than-empty.md)'s explicit zero-step envelope. Checked against [ModelBackedPlanner.plan, _build_plan, _require_steps, and _optional_read_request](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/planning/planner.py). The adapter's model-call allowance defaults to two attempts; this is distinct from ADR-0228's two calls to Planner.plan.
- **Inputs:** [ADR-0211](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0211-the-planner-is-told-which-capabilities-exist-and-an-act-nothing-advertises-is-declined.md) §§1, 3–7 supplies names before each planner call. [ADR-0230](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0230-the-planner-names-a-file-it-was-shown-and-the-loop-fetches-it-into-the-supply.md) §3 supplies the same shown-file listing across the turn; [ADR-0240](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0240-the-planner-asks-by-window-and-label-and-an-empty-structured-read-sends-it-back-to-plan.md) §7 supplies empty structured-read facts on revision. Checked against [LearningLoop._planned](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/loop.py) and the planner's prompt construction. No post-parse capability-membership filter or tool-argument schema is implied.
- **Example artifacts:** The two JSON blocks distinguish a model response from the built `ActionPlan`. Field structure was checked against [planner conversion](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/planning/planner.py), [core plan and read types](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/core/types.py), and [orchestration's revision stamping](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/loop.py), under ADR-0014 §2, ADR-0226 §4, and ADR-0228 §5. [ADR-0145](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0145-arguments-are-checked-before-anyone-is-asked-and-one-dialect-is-read.md) §§1, 4 and the [step runner](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/runner.py) ground the rejection of missing required arguments. The booking capability, its parameter contract, returned memory, identifiers, and timestamp are illustrative. JSON syntax was checked; this is not a captured planner run, booking integration, or dependent-workflow test.

</details>
