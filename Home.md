**What is this system?**

A being, and the ways it meets the world. The **hub** is the being: what persists whichever way you reach it, its memory, its judgment about what it may do, its commitments, and what it does on its own. Sensors bring it input from the world and actuators carry its output back out. A person is part of that world: the client they talk through is a sensor and an actuator bound together by a conversation.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eNqlkj1vwjAQhv9KZNbQlHwQFFVIlA4MFUOjTk2Hi-0QC8eO7HMRAv57DSmIrq3H8_s855PvQKhmnBSkkXpHWzAYvL5VKvCnXH9UpOTKamMr8hmMx_OjUL3DY7B6f_Z3K1c_1SaaY8uDmgu1uaa0w0tssfSpBUUHODgGMZWCbs-OoCItYm-LKNoIbF39QHUXSa4V9OLLQxGIMVgrLILCaCe2IvJNK3LvKdd_0ZS93nL727RY_t9kcS_5ZbZGSFmMWM2h4aFF41PFKM6mCa9DqqU2xWiSx1mW3oN-mIFrWBM3sxvH6jjP8ys3SyazNLnn_NN_uEdPpjduMoUkhVu_NEtiVikSko6bDgQjxYH47-vOG8B4A04iOYUEHOpyrygp0DgeEtczQP4iYGOgG4qnb5Aevuc)

```mermaid
flowchart LR
    SN["Sensors"] -->|input| HUB["Hub<br/>the being"] -->|output| AC["Actuators"]
    click HUB "https://github.com/leonapivato/ai-assistant/wiki/Hub"
    click SN "https://github.com/leonapivato/ai-assistant/wiki/Spokes"
    click AC "https://github.com/leonapivato/ai-assistant/wiki/Spokes"
    style HUB fill:#dbeafe,stroke:#2563eb,color:#172554
    style SN fill:#fdf2f8,stroke:#db2777,color:#831843
    style AC fill:#f0fdf4,stroke:#16a34a,color:#14532d
```

## Where to read

| Page | What you'll understand |
| --- | --- |
| [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) | What the being owns, and what it does on its own between conversations. |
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
