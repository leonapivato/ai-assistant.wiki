**What is this system?**

An assistant, and the ways it meets the world. The **hub** is the assistant itself: one process that remembers, decides and acts for one person. **Spokes** are everything at its edge. Sensors bring it input, actuators carry out its output, and a client does both, so a client is where a person meets the assistant. Arrows point the way information moves.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eNqdkktvozAUhf-K5WzJ0PAIEaoqpbRqF1EXk-lqmIWxr4sVYyM_GlVV__s4UBiyHa-uD-c794rrT0w1A1xiLvWZtsQ4dPhZKxSO9c2bIX2LHh-eHn_X-NjrE9ga_xk_Xw4TBqgTWqFf9__U48vFDcpqY28bE98J1Xt3BVaHYKmkAOUWFkQUQ9q7UA7iuQUDiKAejA09OgBnkbhO2lchaU-dJ25qNybMLlBsLJ5f74P32TeDy7Uh2lphHVEupFqQfGaOL2i9vrsQ4706oNsrIRSDY1-NdyoFPQ1qjVvnelvG8ZtwrW9-UN3FErQivXgPQ8ZErOe-8VmcRBxGqvEyJ7T7j5hpQd_rcx8Shom4kLJcsQYIh8g6E1zlKsm3KTQR1VKbcrUpkjzPlmD4AyPHGU_4buZYkxRFMXG7dLPL0iUXRv_mcp5yPnMFTQmwiUtgc7PNl9y-mrib0DGbuc2WpBmZ58zyNAnrxBHuwHREMFx-4rDK7vKGGXDipcNfESbe6eOHorh0xkOEfc-IgwdBwpPuRvHrL23V9AE)

```mermaid
flowchart LR
    subgraph EDGE["Spokes"]
        direction TB
        SN["Sensors<br/>input"]
        CL["Clients<br/>input and output<br/>where a person meets it"]
        AC["Actuators<br/>output"]
    end
    HUB["Hub<br/>the assistant itself"]
    SN --> HUB
    CL <--> HUB
    HUB --> AC
    click HUB "https://github.com/leonapivato/ai-assistant/wiki/Hub"
    click CL "https://github.com/leonapivato/ai-assistant/wiki/Spokes"
    style HUB fill:#dbeafe,stroke:#2563eb,color:#172554
    style SN fill:#fdf2f8,stroke:#db2777,color:#831843
    style CL fill:#f5f3ff,stroke:#7c3aed,color:#2e1065
    style AC fill:#f0fdf4,stroke:#16a34a,color:#14532d
```

## Where to read

| Page | What you'll understand |
| --- | --- |
| [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) | What the assistant owns, and what it does on its own between conversations. |
| [Spokes](https://github.com/leonapivato/ai-assistant/wiki/Spokes) | What connects to the hub today, and what stays at the edge. |
| [Request lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle) | One request from a client through the hub and back, including questions and approvals. |
| [Task lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Task-lifecycle) | The stages a turn carries a goal through, and the retained goal they share. |
| [Understanding the request](https://github.com/leonapivato/ai-assistant/wiki/Understanding-the-request) | How the assistant reads what was said and ties it to a goal. |
| [Investigating the request](https://github.com/leonapivato/ai-assistant/wiki/Investigating-the-request) | How it gathers evidence before committing to a plan. |
| [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) | How a plan is generated from its inputs. |
| [Execution](https://github.com/leonapivato/ai-assistant/wiki/Execution) | Tool selection, permission and approval, and the reply's account of what happened. |

## Reading the pages

**Process pages** explain how work proceeds and carry one map at one level of detail. **Definition pages** explain what a term means, with an example. Each page names the application revision it was last checked against in its collapsed **Sources and verification** section; a page checked against an older revision may describe behavior that has since changed, and pages are rechecked when next needed rather than on a schedule.

<details>
<summary>About this wiki</summary>

This wiki explains the implemented system and nothing else. Proposals and design under discussion are draft pull requests under `docs/proposals/` in the application repository and become ADRs when accepted; they do not get wiki pages.

| Source | What it establishes |
| --- | --- |
| This wiki | Maintained explanations and diagrams of the implemented system. |
| [Architecture decision records (ADRs)](https://github.com/leonapivato/ai-assistant/tree/main/docs/adr) | Architectural decisions, constraints, and rationale, including amendments. |
| [Code and tests](https://github.com/leonapivato/ai-assistant) | The implementation at the revision identified on a page. |
| [Issues](https://github.com/leonapivato/ai-assistant/issues) and [GitHub Milestones](https://github.com/leonapivato/ai-assistant/milestones) | Issues hold development work, unresolved decisions and evidence; native milestones hold agreed delivery scope and acceptance status. |
| [User guides](https://github.com/leonapivato/ai-assistant/tree/main/docs/guide) | Installation and operating instructions. |

The wiki links to ADRs; ADRs remain self-contained and do not depend on wiki content. Revising a wiki page does not amend an ADR.

Maintainers: use the [page template](https://github.com/leonapivato/ai-assistant/wiki/Page-template) for concept pages and the [maintainer guide](https://github.com/leonapivato/ai-assistant/wiki/Maintaining-the-wiki) for navigation rules, source authority and publishing.

</details>
