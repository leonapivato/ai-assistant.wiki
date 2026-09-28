[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) → **Plan generation**

**How does the planner use the supplied information to produce a structured proposal?**

The hub's planner adapter prepares the model's inputs and converts its response into an [action plan](https://github.com/leonapivato/ai-assistant/wiki/Action-plan). The model proposes steps, reasons, and optional reads; code supplies the plan's identity and checks its structure.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJydVF1PGzEQ_Csr83ppxEdAiioqKFB4oIlCRVvFPOyd9xIrPtu19wIo4b9X9rVHUPvE28nrmdmZXd9GVE6RGIvauMdqiYHh24W0AAA3cym-ODQFVM4yPXEBtNaKbEUfyzA8RasA1ZoC60gKKvRYaqNZU5TiAQaDU5jOpTiLkZrSEGgbObQVa2djT8BLgkC_WoosxUMnPM3Y24xd5RuNU2QypnYBEHxw3kU0PeQ2Q87nUlw-ccCKIVD0zkaCpFK22qhOE9ZotEImBWe5l6lB2_OcZ577jRTpOOP4kxQvXfU-Vbc_KW5hMpdiRtwGC96g7f04nzjRQCBU_zjrCL66Lcw2Ce9RB0BmajxnikANaqvt4lV09ip6lSJRXWjaZiO9z76DP_60s1ATqRKrVa9_1SW7S5yaucxmvAsMyXbSvwzBhbfxbqfBpfkHoFTcwo-5FNPgPC6QKc1kp9pDJ1ny-jUudr1IvtRdq4yuVnADUiyZfRwPhwvNy7b8ULlmaMhZ9HqN7IaoBxijjoyWh496pYeZjcJAW99ylAKkuMmfSSoNBxZkKeRIpNiVO3-PXLc1A5_XBqS4oFpbnc4KqDUZFYu8c_SEjTcErga0gBkFHWq3h8l7epgRqkG_XCDF9yVyXov_7l9-wKhtfCt9_e608-xAis_OsrYtwaPmZdbvXiapN04jPxuCCdTamPGeKglrKiIHt6Lx3sHo-JDKonLGhfHe_snBaHS0C7v-C6vqik562P4xHh5hDzsaHR4oUYiGQoNaifFG8JKa9GdTVGNrWLwUAlt2d8-2EmMOLRWi9elPcKFxEbDpDl9-AwNHuPE)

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

    click I "https://github.com/leonapivato/ai-assistant/wiki/Planner-inputs" "Inputs to plan generation"
    click B "https://github.com/leonapivato/ai-assistant/wiki/Action-plan" "Definition, fields, and example of an action plan"
    click O "https://github.com/leonapivato/ai-assistant/wiki/Read-request" "What the optional read request contains"
    click H "https://github.com/leonapivato/ai-assistant/wiki/Planning" "Continue with the proposed plan"
    style O fill:#dbeafe,stroke:#2563eb,color:#172554
    style H fill:#dcfce7,stroke:#16a34a,color:#14532d
```

The small loop repairs an unusable response within one planner call. It gathers no new evidence. [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning)'s rounds instead call the planner again when read results or evidence arrive.

## What the planner receives

[Planner inputs](https://github.com/leonapivato/ai-assistant/wiki/Planner-inputs) explains the goal, context, evidence, capability names, and read-related information supplied to each call. The adapter combines them with instructions describing the output format and supported read requests.

## What makes a usable proposal?

A step names an intent, an abstract capability, and parameters. A proposal of no steps must explicitly assert `no_capability_needed: true` and give a nonblank reason. That can mean the request needs no tool work or that no advertised capability can perform it; the reason must distinguish those cases.

Code parses the response, assigns step and plan identifiers, and validates the resulting structure. The [read request definition](https://github.com/leonapivato/ai-assistant/wiki/Read-request) shows how model fields become typed asks. A malformed optional read is dropped and logged; usable asks can still survive. It does not force an otherwise valid plan into repair.

**Structural validity does not establish executability.** An unsupported capability can survive parsing, and a parameters object can omit an argument that a selected tool requires. [Tool selection](https://github.com/leonapivato/ai-assistant/wiki/Tool-selection) resolves capabilities and validates tool arguments, and [authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) checks permission.

If the plan itself cannot be built, the adapter sends validation feedback for a bounded repair attempt. Exhausting that allowance raises `PlanningError`; provider errors propagate as provider errors. Neither is converted into a successful zero-step plan.

## Example

Consider the campsite request from the [Riverside example](https://github.com/leonapivato/ai-assistant/wiki/Riverside-example):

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

The proposed booking is still missing a required argument. If it reaches acting unchanged, argument validation must prevent the call under the illustrative tool contract above. A read request is not a condition that automatically makes a proposal safe to execute.

### 2. Evidence returned

Suppose the permitted read completes and supplies this previously unseen memory excerpt:

> Previous reservation: Pine Ridge Campground. Campsite identifier: PR-07.

This is a readable excerpt, not a complete memory-record object. It identifies the previous campsite; it does not establish availability for the new dates or confirm a new reservation.

The new evidence makes the next planning round due: orchestration refreshes the capability list and calls the planner again.

### 3. The revised plan handed on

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

This artifact proposes a reservation. It contains no selected tool, permission decision, or successful booking result. Those belong to [authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) and [acting](https://github.com/leonapivato/ai-assistant/wiki/Acting).

Adding the confirmed booking to the calendar extends the example into dependent work. Its output-reference contract remains an open design detail, so the JSON above does not invent a way to encode that dependency.


## Explore deeper

| Page | What you’ll understand |
| --- | --- |
| [Action plan](https://github.com/leonapivato/ai-assistant/wiki/Action-plan) | Definition, fields, and example of the proposal returned by this process. |

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Planner inputs](https://github.com/leonapivato/ai-assistant/wiki/Planner-inputs) | What information is supplied to each planning call. |
| [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) | How acting runs the reads a plan chooses and returns their results. |
| [Authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) | How proposed actions are checked before they run. |
| [Acting](https://github.com/leonapivato/ai-assistant/wiki/Acting) | How authorized actions are run and their results returned. |

<details>
<summary>Sources and verification</summary>

Implementation and governing clauses inspected at [4e150836](https://github.com/leonapivato/ai-assistant/commit/4e150836f0a3b95352d36ce98bd41b123aecfef9), on 2026-09-10. This is a source review, not an end-to-end workflow test.

- **Generation and repair:** [ADR-0047](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0047-the-model-backed-planner.md) §§2–6, with [ADR-0071](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0071-strengthen-the-planner-envelope-extraction.md)'s extraction replacement and [ADR-0176](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0176-a-planner-may-decline-to-name-a-capability-and-the-decline-is-asserted-rather-than-empty.md)'s explicit zero-step envelope. Checked against [ModelBackedPlanner.plan, _build_plan, _require_steps, and _optional_read_request](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/planning/planner.py). The adapter's model-call allowance defaults to two attempts; this is distinct from ADR-0228's two calls to Planner.plan.
- **Inputs:** [ADR-0211](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0211-the-planner-is-told-which-capabilities-exist-and-an-act-nothing-advertises-is-declined.md) §§1, 3–7 supplies names before each planner call. [ADR-0230](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0230-the-planner-names-a-file-it-was-shown-and-the-loop-fetches-it-into-the-supply.md) §3 supplies the same shown-file listing across the turn; [ADR-0240](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0240-the-planner-asks-by-window-and-label-and-an-empty-structured-read-sends-it-back-to-plan.md) §7 supplies empty structured-read facts on revision. Checked against [LearningLoop._planned](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/loop.py) and the planner's prompt construction. No post-parse capability-membership filter or tool-argument schema is implied.
- **Controller direction (owner, 2026-09-27): Direction, not ratified.** Read results and evidence make the next planning round due, replacing "room within the revision limits" and "if no revision were allowed, the first plan would remain final"; "Execution" is split into authorizing (permission) and acting (the run). Once ratified this would supersede ADR-0228's single revision (§§1, 4) and its final-plan rule.
- **Left open by the direction:** how a step's dependency on an earlier result is represented (the example still invents no encoding), and where tool selection sits relative to authorizing.
- **Example artifacts:** The two JSON blocks distinguish a model response from the built `ActionPlan`. Field structure was checked against [planner conversion](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/planning/planner.py), [core plan and read types](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/core/types.py), and [orchestration's revision stamping](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/loop.py), under ADR-0014 §2, ADR-0226 §4, and ADR-0228 §5. [ADR-0145](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0145-arguments-are-checked-before-anyone-is-asked-and-one-dialect-is-read.md) §§1, 4 and the [step runner](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/runner.py) ground the rejection of missing required arguments. The booking capability, its parameter contract, returned memory, identifiers, and timestamp are illustrative. JSON syntax was checked; this is not a captured planner run, booking integration, or dependent-workflow test.

</details>
