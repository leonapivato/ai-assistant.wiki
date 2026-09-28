[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) → [Planner inputs](https://github.com/leonapivato/ai-assistant/wiki/Planner-inputs) → **Advertised capability names**

**What are advertised capability names?**

Advertised capability names are the names of operations represented by tools in the hub's tool registry. Before each planning call, the hub supplies this list to the planner so it can propose work using the operations the assistant has. A capability describes **what can be done**, such as `send_email`; it does not identify the particular tool that will do it.

## Example

For a hub with a current-time tool and a configured email tool, the list might contain:

```json
["report_current_time", "send_email"]
```

This JSON displays the list's values for explanation; it is not the complete planner prompt. The planner adapter renders the names into its instructions. The registry supplies each name once, in sorted order, even if several tools advertise the same capability.

In a proposed step, the matching field might look like:

```json
{"capability": "send_email"}
```

This is a field excerpt, not a complete step. It says what operation the planner proposes. The step's intent and parameters describe the requested work; [tool selection](https://github.com/leonapivato/ai-assistant/wiki/Tool-selection) later chooses the concrete tool, and [authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) checks the call.

## How to interpret it

| Distinction | Meaning |
| --- | --- |
| Capability name and tool | Several tools can advertise one capability. A name does not choose an account, provider, or tool identifier. |
| Name and argument contract | The capability input contains names only. It does not supply tool definitions, argument schemas, risk, or cost. A recognized name does not establish that the proposed arguments are valid. |
| Advertisement and permission | A registered operation may still require approval or be refused. Appearing in the list grants no permission to perform it. |
| Planning guidance and the later check | The planner is instructed to use advertised names. If it nevertheless proposes an unsupported name, tool selection still checks whether a capable tool exists. Parsing a proposal does not prove it can run. |

The hub reads the list from the same registry that tool selection uses and refreshes it before each planning round. The planner receives the names; it does not discover or register tools itself.

When a requested act has no advertised capability, the planner should propose no steps and explain that limitation. An empty list still allows the assistant to answer from the information already supplied. Reads are actions too, chosen by planning like acts, but they are named by their own [read kinds](https://github.com/leonapivato/ai-assistant/wiki/Read-request); this list is the vocabulary for acts, not a catalogue of all information the hub can gather.

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Plan generation](https://github.com/leonapivato/ai-assistant/wiki/Plan-generation) | How a capability name appears in a complete proposal and plan. |
| [Tool selection](https://github.com/leonapivato/ai-assistant/wiki/Tool-selection) | How a proposed capability is matched to tools and one candidate is selected. |
| [Authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) | How the selected call is checked before it runs. |
| [Acting](https://github.com/leonapivato/ai-assistant/wiki/Acting) | How the authorized call is run and its results returned. |
| [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) | How acting runs the reads planning chooses alongside its acts. |

<details>
<summary>Sources and verification</summary>

Implementation inspected at [4e150836](https://github.com/leonapivato/ai-assistant/commit/4e150836f0a3b95352d36ce98bd41b123aecfef9), on 2026-09-10. This is a source review; the examples are illustrative.

- [ADR-0211](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0211-the-planner-is-told-which-capabilities-exist-and-an-act-nothing-advertises-is-declined.md) §§1, 3–7 governs the names-only input, refresh before each call, decline grounds, and execution backstop. It partially supersedes ADR-0014's input roster and ADR-0176's decline test. Its account of ADR-0016 §5 establishes registry ownership of the sorted, unique vocabulary.
- [Registry.capabilities](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/tools/registry.py), [LearningLoop._planned](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/loop.py), and [planner vocabulary rendering](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/planning/planner.py) confirm assembly, delivery, and rendering. Later ADR-0228 applies the refresh rule to revision; ADR-0240 also retains it.
- Controller direction (owner, 2026-09-27): **Direction, not ratified.** Reads are actions chosen by planning like acts, so the page no longer calls reads a separate process from proposed work; "Execution" is split into authorizing (the check) and acting (the run); names are refreshed before each planning round rather than before "a revised call". Once ratified this would supersede ADR-0226's framing of a read as named "beside" the plan and ADR-0228's single revision.
- Left open by the direction: where tool selection sits relative to authorizing, and whether reads ever share the capability vocabulary; the page keeps read kinds as their own vocabulary.
- The planning-read distinction follows [ADR-0226](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0226-the-planner-names-one-more-read-beside-its-plan-and-the-loop-services-it-into-the-supply.md), as expanded by the read and revision decisions documented on Read servicing.

</details>
