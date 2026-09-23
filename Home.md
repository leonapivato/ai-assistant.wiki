[ai-assistant](https://github.com/leonapivato/ai-assistant) is a project building a personalized assistant around interchangeable language models, long-term memory, and tools. Its design centers on coordinating these parts to understand requests, gather information, and carry out work under explicit permissions.

This wiki explains **the system as it is**: how the code on `main` works, organized by the questions a reader asks, with diagrams and examples. Each page names the application revision it was checked against. Pages describe what is implemented and, where a governing decision goes further than the code, say so plainly. Proposals and design discussion are not kept here; they live in [issues](https://github.com/leonapivato/ai-assistant/issues) and, once decided, in the [ADRs](https://github.com/leonapivato/ai-assistant/tree/main/docs/adr).

It is intended for readers exploring the architecture and contributors reviewing its design. No knowledge of earlier project discussions is assumed.

## Reading the system

| Page | What you’ll understand |
| --- | --- |
| [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) | The hub-and-spokes architecture. |

The overview offers three routes: the hub’s responsibilities, the spokes at its edges, and a request’s journey across them. Each page answers one focused question and links to deeper explanations where needed. Navigation includes published pages only. For installation and operating instructions, use the [user guides](https://github.com/leonapivato/ai-assistant/tree/main/docs/guide).

**Process pages** explain how work moves through the system. Read each map at its stated level, then follow a linked activity for its detailed process or a linked term for its definition. Overview maps show responsibilities and relationships rather than a sequence of steps.

**Definition pages** explain what a term means, show an example, and link back to the processes that use it. For example, [Advertised capability names](https://github.com/leonapivato/ai-assistant/wiki/Advertised-capability-names) explains one input to planning without adding another process map.

## Currency

Pages are updated lazily: a page is rechecked against `main` when it is next read or edited for a purpose, not on a schedule. Its **Sources and verification** section records the revision it was last checked against. A page checked against an older revision may describe behavior that has since changed; the revision is the reader's signal of how much to trust it.

## Sources and authority

| Source | What it establishes |
| --- | --- |
| This wiki | Maintained explanations and diagrams of the implemented system. |
| [Architecture decision records (ADRs)](https://github.com/leonapivato/ai-assistant/tree/main/docs/adr) | Architectural decisions, constraints, and rationale, including amendments. |
| [Code and tests](https://github.com/leonapivato/ai-assistant) | The implementation at the revision identified on a page. |
| [Issues](https://github.com/leonapivato/ai-assistant/issues) and [GitHub Milestones](https://github.com/leonapivato/ai-assistant/milestones) | Issues hold development work, proposals, unresolved decisions and evidence; native milestones hold agreed delivery scope and acceptance status. |
| [User guides](https://github.com/leonapivato/ai-assistant/tree/main/docs/guide) | Installation and operating instructions. |

The wiki links to ADRs; ADRs remain self-contained and do not depend on wiki content. Revising a wiki page does not amend an ADR.

<details>
<summary>Maintaining these notes</summary>

Use the [page template](https://github.com/leonapivato/ai-assistant/wiki/Page-template) for concept pages. It defines the reading layout, diagram conventions, and placement of supporting evidence.

The [maintainer guide](https://github.com/leonapivato/ai-assistant/wiki/Maintaining-the-wiki) explains how to continue this work, including source authority and the publishing process.

</details>
