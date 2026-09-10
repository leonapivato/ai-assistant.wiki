[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) → **Planner inputs**

**What information does each planning call receive?**

Orchestration supplies the goal and the information available to this turn. The planner adapter combines those inputs with instructions describing the proposal format and supported read requests.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJy1VMtu2zAQ_JUFfTVrNK1bQIcAReKkhx6MBkiBmDmsyJXFhiJVcmnHCPLvhSQ_UyAHAz0JkIaa4czsvggdDIlCVC6sdY2R4cdP5QEAbhdK3AZ0SjyClJcwXygxd-hhSZ4isg1eiccBe7VQ4irHSJ5BB8_0zPtjA2K2UOIut62zZIBW1pDX9AZzv1Dim1lRZJvIgMYWS-ssb8BjQ-kN-qb7Yx3WHirr_vn6sFBi1rS8gUhooELNx5ABpJ3VT3ALStTMbSomk6XlOpcfdGgmjoLH1q6QwwStxJRsYvQ8WdsnO-mckeiN1MO15f7aoMSvGhm4Jgjlb9JsVwToDSTLufcN3c6l_hltmZmUOBZ19X9E6dOQwFDS0Zadfcfss3PYd_HKQ7zHXqRd-jr4FcXUO9H7EkmHaBI0hP5Ux_05Og4VkocKyW2FQIlrqqy3e3Z6xqZ1lCBUgO-171jYzVkGdW2V27a-LyTtiw3UFeQt_8M5_P08yG4e5HYedvkg_MnobLWxfgnUj03imDXnSGaYICbnUh9k69B7iqeC5ucI6taJPF4noMT3sO5YEoH1beYEJenQECC0MbQhdQtpIE68cQTzziVXjExJWNE4cQxPVIwupl8-UTnWwYVYjD5-vZhOP4uxaCg2aI0oXgTX1HSbz1CF2bF4HQvMHO42XouCY6axyK1BpmuLy4jN8PL1L1lB0I8)

```mermaid
flowchart LR
    G["Goal"] --> P["Plan generation"]
    C["Current context"] --> P
    E["Supplied evidence"] --> P
    V["Advertised capability names"] --> P
    F["Shown files"] --> P
    Z["Empty read facts"] --> P

    click G "https://github.com/leonapivato/ai-assistant/wiki/Goal-and-current-context" "What the objective and situational context contribute"
    click C "https://github.com/leonapivato/ai-assistant/wiki/Goal-and-current-context" "What current context describes"
    click E "https://github.com/leonapivato/ai-assistant/wiki/Supplied-evidence" "What the supplied conversation and records mean"
    click V "https://github.com/leonapivato/ai-assistant/wiki/Advertised-capability-names" "Definition and examples of advertised capability names"
    click F "https://github.com/leonapivato/ai-assistant/wiki/Shown-files" "Definition and examples of shown file entries"
    click Z "https://github.com/leonapivato/ai-assistant/wiki/Empty-read-facts" "What a qualifying empty structured read tells the planner"
    click P "https://github.com/leonapivato/ai-assistant/wiki/Plan-generation" "How these inputs become a proposal"
    style P fill:#dbeafe,stroke:#2563eb,color:#172554
```

The arrows show the information supplied to one planning call. They do not prescribe an order of retrieval. Continue to [Plan generation](https://github.com/leonapivato/ai-assistant/wiki/Plan-generation) to see how it becomes a proposal.

## What the inputs contribute

| Input | What it contributes |
| --- | --- |
| [Goal and current context](https://github.com/leonapivato/ai-assistant/wiki/Goal-and-current-context) | The objective, its goal details, and situational information such as time. |
| [Supplied evidence](https://github.com/leonapivato/ai-assistant/wiki/Supplied-evidence) | Conversation and retrieved records; on revision, the accumulated read evidence. |
| [Advertised capability names](https://github.com/leonapivato/ai-assistant/wiki/Advertised-capability-names) | Names of operations represented in the registry that Execution also uses. |
| [Shown files](https://github.com/leonapivato/ai-assistant/wiki/Shown-files) | Listed file entries the planner may name in a read request, before receiving their contents. |
| [Empty read facts](https://github.com/leonapivato/ai-assistant/wiki/Empty-read-facts) | The earlier structured asks whose qualifying reads returned no records. |

**The capability input tells the planner which operations it may propose.** It contains names only; Execution still selects a tool, validates arguments, and determines permission. Select **Advertised capability names** in the map for its definition and examples.

**A revision receives updated evidence.** Orchestration supplies the accumulated records and refreshes capability names before another planner call. The shown-file listing stays the same across the turn. Empty read facts describe qualifying earlier asks, and are absent on the first planning call. Each input in the map opens a definition and example.

## Explore deeper

| Page | What you’ll understand |
| --- | --- |
| [Advertised capability names](https://github.com/leonapivato/ai-assistant/wiki/Advertised-capability-names) | Definition and examples of the operation names supplied to the planner. |
| [Goal and current context](https://github.com/leonapivato/ai-assistant/wiki/Goal-and-current-context) | Definition and example of the objective and the situation in which it is pursued. |
| [Supplied evidence](https://github.com/leonapivato/ai-assistant/wiki/Supplied-evidence) | What conversation and records contribute, and how their source and labels should be read. |
| [Shown files](https://github.com/leonapivato/ai-assistant/wiki/Shown-files) | What file listings and F-labels mean before a fetch. |
| [Empty read facts](https://github.com/leonapivato/ai-assistant/wiki/Empty-read-facts) | What a qualifying empty structured read contributes without adding a record. |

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
