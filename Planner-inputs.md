[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) → **Planner inputs**

**What information does each planning call receive?**

The hub supplies **six inputs** to each planner call. They describe the user's objective, the situation, the evidence already gathered, and the operations and files the planner can name. The planner adapter turns those inputs into messages for the model, adding instructions about the proposal format and supported read requests.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJy1VV1v00AQ_Cur62tMRKEgRagSSj94QBBRVERjHtZ362Tp-c69WycNVf87unPaNCkIKRJPtmzvzNzuzPpOaW9IjVRt_VLPMQh8_FI6AIDzaanOPdp3VRgef_ddgEA3HUUBdAZmHi0YEmQbS_UDiuIYJtNSTSw6RyEXTYJvfSRAaC26XOZbYe_QQiA0qbDnGk9LNe5CICegvRO6lYzwlRvKdZGlwyel7GYb2h7jdFqqi65tLZMBWrAhpymjjL1bUIi5PqMFksC0oHSnfTC7UJfTUr03CwrCkQxobLFiy7IChw3FDPq5pZARI7ADmROI90ncjKOE1Q7iWRI390sHNds1wqeENYDIvyhmWY03XLPudQo3tKvralqq06aVVZF6ADVq6aFOMVimAFFCp6UL-WRo-pcyR0lH7oIjA87_4dA9vLasr-EcSjUXaeNoOJyxzLvqhfbN0JJ32PICxQ-RC4yRo6CT4ZKveZiMUqAzhe6nWKynWCoo1bckIHXIVz9JCy-ez3T9eb4GrjqhUj0VNf4_ovS258BQ1IGr1Pin7Kf7sD94sXjw4nYv4oNV9XN35vFAQ-i2dVzuo2Nj5GJj5CIbOSs6oZodP7LTLTatpQi-Bvx7BraFne3VoJSHIufhX0LiY3SAkkF2-a_24d8kqchJ2swH4aZDy_WK3QwofbabLBCyNuZBtv3G2xY02UdQ2p3FjNx6sWQ9H_wysUQCdm0nESrSvsk7NW9XtA_EUVaWYJK6ZEcHpiKsaRAl-GsaHRwevXlF1UB768Po4OXbw6Oj12qgGgoNslGjOyVzatKPwFCNnRV1P1DYib9YOa1GEjoaqK41KHTCOAvY9A_vfwPiZTTf)

```mermaid
flowchart LR
    G["Goal<br/>Your request and goal details"] --> P["Planner<br/>Propose a plan and optional reads"]
    C["Current context<br/>Time and situational readings"] --> P
    E["Supplied evidence<br/>Conversation and retrieved records"] --> P
    V["Advertised capability names<br/>Operations in the tool registry"] --> P
    F["Shown files<br/>Names, sizes and modification times"] --> P
    Z["Empty-read facts<br/>Earlier structured reads<br/>that returned no records"] --> P

    click G "https://github.com/leonapivato/ai-assistant/wiki/Goal-and-current-context" "What the objective and situational context contribute"
    click C "https://github.com/leonapivato/ai-assistant/wiki/Goal-and-current-context" "What current context describes"
    click E "https://github.com/leonapivato/ai-assistant/wiki/Supplied-evidence" "What the supplied conversation and records mean"
    click V "https://github.com/leonapivato/ai-assistant/wiki/Advertised-capability-names" "Definition and examples of advertised capability names"
    click F "https://github.com/leonapivato/ai-assistant/wiki/Shown-files" "Definition and examples of shown file entries"
    click Z "https://github.com/leonapivato/ai-assistant/wiki/Empty-read-facts" "What a qualifying empty structured read tells the planner"
    click P "https://github.com/leonapivato/ai-assistant/wiki/Plan-generation" "How these inputs become a proposal"
    style P fill:#dbeafe,stroke:#2563eb,color:#172554
```

Each arrow is one input supplied to the planner. This is an input map, not a sequence of retrieval steps. Empty inputs still have a place in this contract: for example, every first planning call receives an empty collection of empty-read facts. Select an input for its definition and examples, or select the planner to continue to [Plan generation](https://github.com/leonapivato/ai-assistant/wiki/Plan-generation).

## What the inputs contribute

| Input | Where it comes from | What the planner receives |
| --- | --- | --- |
| [Goal](https://github.com/leonapivato/ai-assistant/wiki/Goal-and-current-context) | The hub forms the conversational goal from the user's message, trimming surrounding whitespace without rewriting it. | The objective. The model is shown its statement, status, provenance source, and deadline if present. |
| [Current context](https://github.com/leonapivato/ai-assistant/wiki/Goal-and-current-context) | Context assembly for this activation. | The reference time, time-of-day category, whether it is a weekend and within working hours, and available source readings such as calendar or email context. |
| [Supplied evidence](https://github.com/leonapivato/ai-assistant/wiki/Supplied-evidence) | Recent conversation, relevance retrieval, and the supplement of relevant past episodes; later, successful read servicing. | The selected records, retaining their source and standing. This is a supplied selection, not the whole memory store. |
| [Advertised capability names](https://github.com/leonapivato/ai-assistant/wiki/Advertised-capability-names) | The tool registry, read immediately before each planning call. | Operation names such as `send_email`. This input contains no concrete tool definitions, argument schemas, or permission decisions. |
| [Shown files](https://github.com/leonapivato/ai-assistant/wiki/Shown-files) | The configured file source's listing, obtained once for the activation. | File names, sizes, and modification times, rendered with labels such as `F2`. File contents require a successful read. |
| [Empty-read facts](https://github.com/leonapivato/ai-assistant/wiki/Empty-read-facts) | A qualifying structured read completed earlier in this activation. | The original ask whose read returned no records, carried back unchanged. This input is empty on the first planning call. |

**Some information is gathered before the planner is called.** The hub reads recent conversation and retrieves relevant stored records to build the initial supply. A later [read request](https://github.com/leonapivato/ai-assistant/wiki/Read-request) asks for additional evidence after the planner has seen those inputs. Any audience filtering required for the operation applies before information is supplied to the planner.

## What changes on a later round?

Read results and evidence make the next [planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) round due. On that round:

- The **goal, current context, and shown-file listing stay the same**. The initial conversation and memory retrieval are not repeated.
- **Supplied evidence grows** with the records admitted by successful read servicing, with duplicates removed.
- **Capability names are refreshed** from the registry immediately before the new call.
- **Empty-read facts may now be present** if a qualifying structured read returned no records.

The previous plan itself is not supplied as an input. Each planning call starts a fresh model conversation built from these six inputs. The model receives no planning-call counter or remaining planning-time budget; orchestration enforces those limits.

## What the model is shown

The planner adapter builds two messages before asking the model for a proposal:

- **System instructions:** the proposal format, the advertised capability names, and guidance on the supported read requests. The available file listing and record labels determine which corresponding read options are described.
- **Request and evidence:** the goal, current context, supplied records, shown-file listing, and any empty-read facts.

These messages are assembled inside the planner adapter. The instructions are not a seventh input supplied by the hub. [Plan generation](https://github.com/leonapivato/ai-assistant/wiki/Plan-generation) shows how the model's response becomes a plan.

## Example

For “Reserve our usual campsite for next weekend,” the goal carries that request. The context provides the reference time. Recent conversation may supply the party size, while retrieved records may identify the usual campsite. The capability list tells the planner whether it can propose a booking. A shown trip-notes file contributes its listing until read, and empty-read facts are initially absent.

If the planner chooses a read and authorizing allows it, the next planning round receives the returned evidence and any qualifying empty-read fact. It uses the same goal and context, with refreshed capability names, to produce another proposal. This example illustrates the inputs; it does not assert that a booking integration is configured or that a reservation succeeds.

## Explore deeper

| Page | What you’ll understand |
| --- | --- |
| [Advertised capability names](https://github.com/leonapivato/ai-assistant/wiki/Advertised-capability-names) | Definition and examples of the operation names supplied to the planner. |
| [Goal and current context](https://github.com/leonapivato/ai-assistant/wiki/Goal-and-current-context) | The snapshot of the situation planning works in, and what replaces the goal. |
| [Supplied evidence](https://github.com/leonapivato/ai-assistant/wiki/Supplied-evidence) | What conversation and records contribute, and how their source and labels should be read. |
| [Shown files](https://github.com/leonapivato/ai-assistant/wiki/Shown-files) | What file listings and F-labels mean before a fetch. |

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Plan generation](https://github.com/leonapivato/ai-assistant/wiki/Plan-generation) | How the inputs become a structured proposal. |
| [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) | How acting runs a chosen read and returns its results. |
| [Empty read facts](https://github.com/leonapivato/ai-assistant/wiki/Empty-read-facts) | What a qualifying empty structured read contributes without adding a record. |

<details>
<summary>Sources and verification</summary>

Implementation and governing clauses inspected at [7fbc7eac](https://github.com/leonapivato/ai-assistant/commit/7fbc7eacb74b564c7ca1d91a90787da79916824d), on 2026-09-11. This is a source review, not an end-to-end workflow test.

- **Inputs:** [ADR-0211](https://github.com/leonapivato/ai-assistant/blob/7fbc7eacb74b564c7ca1d91a90787da79916824d/docs/adr/0211-the-planner-is-told-which-capabilities-exist-and-an-act-nothing-advertises-is-declined.md) §§1, 3–7 supplies names before each planner call. [ADR-0230](https://github.com/leonapivato/ai-assistant/blob/7fbc7eacb74b564c7ca1d91a90787da79916824d/docs/adr/0230-the-planner-names-a-file-it-was-shown-and-the-loop-fetches-it-into-the-supply.md) §3 supplies the same shown-file listing across the turn; [ADR-0240](https://github.com/leonapivato/ai-assistant/blob/7fbc7eacb74b564c7ca1d91a90787da79916824d/docs/adr/0240-the-planner-asks-by-window-and-label-and-an-empty-structured-read-sends-it-back-to-plan.md) §7 supplies empty structured-read facts on revision. Checked against [LearningLoop._planned](https://github.com/leonapivato/ai-assistant/blob/7fbc7eacb74b564c7ca1d91a90787da79916824d/src/ai_assistant/orchestration/loop.py) and the planner's prompt construction. No post-parse capability-membership filter or tool-argument schema is implied.
- **Initial assembly:** [LearningLoop._turn](https://github.com/leonapivato/ai-assistant/blob/7fbc7eacb74b564c7ca1d91a90787da79916824d/src/ai_assistant/orchestration/loop.py) forms the goal from the utterance, assembles context, and combines recent conversation, retrieved beliefs, and the episodic supplement before the first planner call. ADR-0228 §1 fixes one initial assembly per turn. The details of current context and record rendering remain on their linked definitions.
- **Assembly and rendering:** [LearningLoop.respond and _planned](https://github.com/leonapivato/ai-assistant/blob/7fbc7eacb74b564c7ca1d91a90787da79916824d/src/ai_assistant/orchestration/loop.py) supplies goal, context, memories, capabilities, files, and empty_reads. [ModelBackedPlanner.plan](https://github.com/leonapivato/ai-assistant/blob/7fbc7eacb74b564c7ca1d91a90787da79916824d/src/ai_assistant/planning/planner.py) builds the system and user messages. The six arrows correspond to the six arguments of Planner.plan: goal, context, memories, capabilities, files, and empty_reads. ModelBackedPlanner.plan constructs a fresh system/user message pair on each call; _render_request shows the goal, temporal and source context, records, file listing, and empty-read facts. The system message adds the response contract and read guidance. These instructions are adapter-owned, not another Planner.plan argument. The previous plan and orchestration audit are not passed to the planner.
- **Controller direction (owner, 2026-09-27): Direction, not ratified.** This page now calls a request's processing an activation and a second planner call the next planning round, due whenever read results or evidence arrive; empty read facts moved under Read servicing in the page tree. Once ratified this would supersede ADR-0228's single revision per turn (§§1, 4), on which the old "What changes on a revision?" section rested.
- **Left open by the direction:** whether a later round receives the previous plan (this page keeps the ratified "not supplied"; the direction has planning take up a plan held in a story, which is across activations), and how the goal input changes now that stories replace goals.
- **Revision evidence:** [ADR-0228](https://github.com/leonapivato/ai-assistant/blob/7fbc7eacb74b564c7ca1d91a90787da79916824d/docs/adr/0228-a-serviced-read-may-revise-the-plan-once-and-the-turn-stops-looking-at-a-bound-or-a-deadline.md) §§1, 7–8 and ADR-0240 §§6–7 govern accumulated evidence and the empty structured-read fact. The file listing's stability is ADR-0230 §3; capability refresh is ADR-0211 §3 applied to each planning call.

</details>
