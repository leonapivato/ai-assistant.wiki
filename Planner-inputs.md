[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) → **Planner inputs**

**What information does each planning call receive?**

Orchestration supplies the goal and the information available to this turn. The planner adapter combines those inputs with instructions describing the proposal format and supported read requests.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJxdkMFq3EAMhl9FaK_rmqbdFkwIlLRNDz0sDfTiyUGekddix6NhRt7tEvLuxSwtIVfxfb_06xlnLjNJwO4ZbeKZscPAIy3R8GWLtJg-XpLHzsrCW1xyIOOvQodC87-h17BqY9Szn6gY_PzlEgDAQ-_wQSk6fIKmuYN973AfKcGBExcy0eTw6cre9w7vl1I4GXhNxn_sv3YlvvUOH5eco3AAPkng5PkN87t3-CWcuJhUDuAp0yBR7AKJZq5v6O9r4qTnBKNErrdDae8oBeA526UpTAFG8vZau4o-ij_CHhxOZrl2bXsQm5bhnde5jayJspzItCVpqFapRsnasxylXfs3r_uDwx96Bpu4MkjKi1UY2OvMQJCLZq3rB6-Lq10iw369N3abMDCNvK1W9Mjd5mb36QMPW69RS7d5__lmt_uIL38BAf-gJw)

```mermaid
flowchart LR
    G["Goal"] --> P["Plan generation"]
    C["Current context"] --> P
    E["Supplied evidence"] --> P
    V["Advertised capability names"] --> P
    F["Shown files<br/>and empty-read facts"] --> P

    click P "https://github.com/leonapivato/ai-assistant/wiki/Plan-generation" "How these inputs become a proposal"
    style P fill:#dbeafe,stroke:#2563eb,color:#172554
```

The arrows show the information supplied to one planning call. They do not prescribe an order of retrieval. Continue to [Plan generation](https://github.com/leonapivato/ai-assistant/wiki/Plan-generation) to see how it becomes a proposal.

## What the inputs contribute

| Input | What it contributes |
| --- | --- |
| Goal and current context | The request, its goal details, and situational information such as time. |
| Supplied evidence | Conversation and retrieved records; on revision, the accumulated read evidence. |
| Advertised capabilities | Names from the registry that Execution also uses. |
| Shown files and empty-read facts | File labels the model may name, and qualifying structured reads that returned nothing. |

**The capability input contains names only.** It does not include tool definitions, argument schemas, risk, or cost. The model's general knowledge cannot create a capability the assistant lacks. Execution still resolves the proposed capability, validates arguments, and determines permission.

**A revision receives updated evidence.** Orchestration supplies the accumulated records and refreshes capability names before another planner call. The shown-file listing stays the same across the turn. A qualifying empty structured read supplies the ask that returned no records; it does not establish that the requested information cannot exist elsewhere.

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Plan generation](https://github.com/leonapivato/ai-assistant/wiki/Plan-generation) | How the inputs become a structured proposal. |
| [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) | How requested evidence can enter the turn. |
| [Plan revision](https://github.com/leonapivato/ai-assistant/wiki/Plan-revision) | When the planner may receive another call. |

<details>
<summary>Sources and verification</summary>

Implementation and governing clauses inspected at [4e150836](https://github.com/leonapivato/ai-assistant/commit/4e150836f0a3b95352d36ce98bd41b123aecfef9), on 2026-09-10. This is a source review, not an end-to-end workflow test.

- **Inputs:** [ADR-0211](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0211-the-planner-is-told-which-capabilities-exist-and-an-act-nothing-advertises-is-declined.md) §§1, 3–7 supplies names before each planner call. [ADR-0230](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0230-the-planner-names-a-file-it-was-shown-and-the-loop-fetches-it-into-the-supply.md) §3 supplies the same shown-file listing across the turn; [ADR-0240](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0240-the-planner-asks-by-window-and-label-and-an-empty-structured-read-sends-it-back-to-plan.md) §7 supplies empty structured-read facts on revision. Checked against [LearningLoop._planned](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/loop.py) and the planner's prompt construction. No post-parse capability-membership filter or tool-argument schema is implied.
- **Assembly and rendering:** [LearningLoop.respond and _planned](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/loop.py) supplies goal, context, memories, capabilities, files, and empty_reads. [ModelBackedPlanner.plan](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/planning/planner.py) builds the system and user messages. The diagram groups these inputs for explanation; it does not add a new planning-input type.
- **Revision evidence:** [ADR-0228](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0228-a-serviced-read-may-revise-the-plan-once-and-the-turn-stops-looking-at-a-bound-or-a-deadline.md) §§1, 7–8 and ADR-0240 §§6–7 govern accumulated evidence and the empty structured-read fact. The file listing's stability is ADR-0230 §3; capability refresh is ADR-0211 §3 applied to each planning call.

</details>
