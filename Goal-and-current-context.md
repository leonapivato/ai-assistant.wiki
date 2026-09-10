[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) → [Planner inputs](https://github.com/leonapivato/ai-assistant/wiki/Planner-inputs) → **Goal and current context**

**How do the goal and current context guide planning?**

The **goal** describes the objective the assistant is trying to pursue. **Current context** describes the situation in which it is responding: a reference time and relevant situational readings. Together they tell the planner what to work toward and what “now” means.

They have different lifetimes. A goal can outlive one conversational turn or one plan. Current context is assembled for the request; it is not a stored copy of the assistant's whole knowledge.

## Example

For “Reserve our usual campsite for next weekend,” the inputs could be understood as:

| Input | Example meaning |
| --- | --- |
| Goal statement | Reserve the usual campsite for next weekend. |
| Goal status | The objective is active. |
| Goal deadline, if supplied | A deadline for the objective, separate from dates mentioned in the request. |
| Context reference time | `2026-09-10T18:00:00+00:00`, used to interpret relative language. |
| Temporal context | Whether this is a weekend, the local time-of-day category, and whether it falls within configured working hours. |
| Optional source context | A calendar or email reading produced during this context assembly, if one is available. |

This is a readable illustration, not a complete serialization or a booking specification. The request may still need clarification about dates. Its reference time does not identify the campsite; that may come from [Supplied evidence](https://github.com/leonapivato/ai-assistant/wiki/Supplied-evidence).

## How to interpret them

The goal also carries provenance: where the objective came from. A goal's existence or active status does not grant permission for its proposed steps, and a produced plan does not establish that the goal was achieved.

Source context is presented as the source's report, distinguishable from the hub's own temporal values. It does not turn an external report into a user instruction.

An absent optional context reading carries no explanation for its absence. For example, missing calendar context does not establish that a calendar is disconnected, unconfigured, empty, or inaccessible. The planner should not invent one of those diagnoses.

Current context, retrieved evidence, advertised capabilities, and shown files remain separate inputs. A context field describes the situation; it does not register a tool or authorize a read.

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Supplied evidence](https://github.com/leonapivato/ai-assistant/wiki/Supplied-evidence) | Conversation and records that can fill in what the request leaves unstated. |
| [Action plan](https://github.com/leonapivato/ai-assistant/wiki/Action-plan) | The proposal associated with a goal. |

<details>
<summary>Sources and verification</summary>

Design and implementation inspected at [4e150836](https://github.com/leonapivato/ai-assistant/commit/4e150836f0a3b95352d36ce98bd41b123aecfef9), on 2026-09-10. Source review; examples are illustrative.

- [ADR-0014](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0014-planning-model.md) defines goals and their relationship to plans. [ADR-0008](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0008-context-model.md) defines current context, with source-facet rules expanded by [ADR-0096](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0096-a-context-facet-carries-its-source-and-its-two-instants.md) and the absence semantics retained by [ADR-0097](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0097-a-grant-is-a-recorded-user-act-on-a-source-and-revoking-it-is-prospective.md).
- Checked against [Goal and CurrentContext](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/core/types.py) and [planner request and facet rendering](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/planning/planner.py). The optional email facet follows ADR-0140 as recorded on CurrentContext; this page does not prescribe a new context field or relative-date parsing contract.

</details>
