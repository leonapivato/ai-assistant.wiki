[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) → [Plan generation](https://github.com/leonapivato/ai-assistant/wiki/Plan-generation) → **Action plan**

**What is an action plan, and what does it establish?**

An **action plan** is the recorded proposal for how to pursue a goal. It contains zero or more proposed steps, a reason, and optionally a [read request](https://github.com/leonapivato/ai-assistant/wiki/Read-request). The plan records what was proposed; permission decisions and the results of acting are recorded separately.

The system calls this object `ActionPlan`. A step names a capability and its arguments. It leaves the choice of concrete tool to [Tool selection](https://github.com/leonapivato/ai-assistant/wiki/Tool-selection).

## Example

For a request to check the current time, a plan could look like this:

```json
{
  "id": "plan-time-1",
  "goal_id": "goal-time",
  "created_at": "2026-09-10T18:00:00Z",
  "rationale": "Use the current-time capability to answer the request.",
  "steps": [
    {
      "id": "step-time-1",
      "intent": "Check the current time",
      "capability": "report_current_time",
      "parameters": {}
    }
  ],
  "read_request": null,
  "supersedes": null
}
```

This is an illustrative plan, not a captured run. Code assigns the identifiers and timestamp when building the plan. The capability is a proposed operation, not the identifier of the tool that will run. No time value or successful result appears here because the call has not happened.

## What the fields mean

| Field | Meaning |
| --- | --- |
| `id` | Identity of this particular proposal. A revision has a new identity. |
| `goal_id` | The goal this proposal pursues. Several plans can concern the same goal. |
| `created_at` | When the plan was produced, as a timestamp with a time zone. |
| `rationale` | Why this work was proposed. A model proposal with no steps must explain why. |
| `steps` | Proposed work. Each step has an identity, an intent, a capability name, and parameters. |
| `read_request` | Evidence the planner asked the hub to obtain. `null` means no read was requested. |
| `supersedes` | The earlier plan replaced by this revision. `null` means this plan replaced none. Orchestration establishes this link. |

## How to interpret it

**A plan is preserved when thinking changes.** Revision produces a new plan and keeps the predecessor. The `supersedes` link records the relationship even when the first plan was never executed. The plan's step parameters are preserved too; execution does not quietly rewrite the proposal.

**Zero steps has more than one meaning.** The assistant may be able to answer from the supplied information, or it may lack a capability needed for the requested act. The reason distinguishes those cases. A plan with no act steps can still choose reads. An empty step list does not mean the user's goal was achieved.

**The model response and the stored plan have different jobs.** The response supplies the proposal's content; code builds the plan. For example, `no_capability_needed: true` is a marker required in a model response that proposes no steps. It is not a field of `ActionPlan` and does not assert that the user's goal needed no action. [Plan generation](https://github.com/leonapivato/ai-assistant/wiki/Plan-generation) shows the conversion with a worked example.

**The plan handed onward is the latest one.** It may be the first proposal or a later round's. It can still have incomplete arguments. Authorizing checks the work before anything runs.

The intended workflow can include steps that depend on earlier results. The rules for representing those dependencies and passing results between steps remain open design work. The example above does not invent fields for those unsettled contracts.

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Read request](https://github.com/leonapivato/ai-assistant/wiki/Read-request) | Definition and examples of the reads a plan chooses. |
| [Tool selection](https://github.com/leonapivato/ai-assistant/wiki/Tool-selection) | How a step's capability and parameters lead to a concrete tool. |
| [Authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) | How each action in the plan is checked before it runs. |
| [Acting](https://github.com/leonapivato/ai-assistant/wiki/Acting) | How the plan's actions are run and their results returned. |

<details>
<summary>Sources and verification</summary>

Design and implementation inspected at [4e150836](https://github.com/leonapivato/ai-assistant/commit/4e150836f0a3b95352d36ce98bd41b123aecfef9), on 2026-09-10. Source review; the example is illustrative.

- [ADR-0014](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0014-planning-model.md) §§2–4 separates the frozen proposal from execution state. Its recorded partial supersession by [ADR-0228](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0228-a-serviced-read-may-revise-the-plan-once-and-the-turn-stops-looking-at-a-bound-or-a-deadline.md) §5 adds the predecessor link for revision before execution.
- Controller direction (owner, 2026-09-27): **Direction, not ratified.** The plan handed onward is the latest round's rather than "final for this turn"; reads are actions a plan chooses; "Execution" is split into authorizing and acting. Once ratified this would supersede ADR-0228's final-plan rule and single revision (§§1, 4). The direction's plan also carries timers, watches and where to reply, which `ActionPlan` has no fields for; that change needs its own ADR.
- Left open by the direction: how dependencies between steps are represented, and whether `goal_id` gives way to story links now that stories replace goals.
- [ADR-0176](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0176-a-planner-may-decline-to-name-a-capability-and-the-decline-is-asserted-rather-than-empty.md) defines the empty-step model envelope, as modified by [ADR-0211](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0211-the-planner-is-told-which-capabilities-exist-and-an-act-nothing-advertises-is-declined.md) §§4–6. [ADR-0226](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0226-the-planner-names-one-more-read-beside-its-plan-and-the-loop-services-it-into-the-supply.md) adds the read request.
- Checked against [PlanStep and ActionPlan](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/core/types.py), [planner conversion](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/planning/planner.py), and [orchestration's revision stamping](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/loop.py). The plan type permits an absent rationale; the model's no-step envelope imposes the stronger nonblank-reason rule described above.

</details>
