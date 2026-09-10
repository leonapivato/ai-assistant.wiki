[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) → **Planner inputs**

**What information does each planning call receive?**

Orchestration supplies the goal and the information available to this turn. The planner adapter combines those inputs with instructions describing the proposal format and supported read requests.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJydkkFr3EAMhf-K0F7tmibdFkwJlCRNDz0sDeTiyUGekddixzPDjLybJeS_F3dLs-SQQ6_iPemTnp7RRsfY4uDjwY6UFX7-MgEA4K4zeBfJG3yEur6CTWdw4ynAlgNnUonB4ONJe90ZvJ5z5qBgY1B-0n-2k-K2M3g_p-SFHfBeHAfLbzQPncFvbs9ZpbADS4l68aJHCDRxeaP-vnQc4yHAIJ7L1z43VxQc8JT0WGcmBwNZPbedjNaL3cEDGBxVU2mbZis6zv0HG6fGcwyUZE8aG5KaSpGiFLQ5yE6aV7r6la7-SwcGb3iQIMtp4A_KE03Jc4E4AL232DnY5n_AlmDq82DA4I94AB25MEhIsxbo2caJgSDlmGJZoj0NLnr0DJvlkL5duZ5p4KpojjtuVxfrz5fcVzb6mNvVxy8X6_UnrHDiPJE4bJ9RR56WH3I80OwVXyqkWeP9MVhsNc9c4ZwcKd8IbTNNp-LLb1Cp1-8)

```mermaid
flowchart LR
    G["Goal"] --> P["Plan generation"]
    C["Current context"] --> P
    E["Supplied evidence"] --> P
    V["Advertised capability names"] --> P
    F["Shown files<br/>and empty-read facts"] --> P

    click V "https://github.com/leonapivato/ai-assistant/wiki/Advertised-capability-names" "Definition and examples of advertised capability names"
    click P "https://github.com/leonapivato/ai-assistant/wiki/Plan-generation" "How these inputs become a proposal"
    style P fill:#dbeafe,stroke:#2563eb,color:#172554
```

The arrows show the information supplied to one planning call. They do not prescribe an order of retrieval. Continue to [Plan generation](https://github.com/leonapivato/ai-assistant/wiki/Plan-generation) to see how it becomes a proposal.

## What the inputs contribute

| Input | What it contributes |
| --- | --- |
| Goal and current context | The request, its goal details, and situational information such as time. |
| Supplied evidence | Conversation and retrieved records; on revision, the accumulated read evidence. |
| [Advertised capability names](https://github.com/leonapivato/ai-assistant/wiki/Advertised-capability-names) | Names of operations represented in the registry that Execution also uses. |
| Shown files and empty-read facts | File labels the model may name, and qualifying structured reads that returned nothing. |

**The capability input tells the planner which operations it may propose.** It contains names only; Execution still selects a tool, validates arguments, and determines permission. Select **Advertised capability names** in the map for its definition and examples.

**A revision receives updated evidence.** Orchestration supplies the accumulated records and refreshes capability names before another planner call. The shown-file listing stays the same across the turn. A qualifying empty structured read supplies the ask that returned no records; it does not establish that the requested information cannot exist elsewhere.

## Explore deeper

| Page | What you’ll understand |
| --- | --- |
| [Advertised capability names](https://github.com/leonapivato/ai-assistant/wiki/Advertised-capability-names) | Definition and examples of the operation names supplied to the planner. |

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
