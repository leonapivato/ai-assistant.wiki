[ai-assistant](https://github.com/leonapivato/ai-assistant) is a project building a personalized assistant around interchangeable language models, long-term memory, and tools. Its design centers on coordinating these parts to understand requests, gather information, and carry out work under explicit permissions.

This wiki describes the **future vision of the system**: how its parts should work together and the user experiences that architecture should enable. Diagrams, explanations, and examples describe the intended design; they are not a feature-availability guide. Use code, tests, and issues to establish what is implemented today.

It is intended for readers exploring the architecture and contributors reviewing its design. No knowledge of earlier project discussions is assumed.

## Reading the system

| Page | What you’ll understand |
| --- | --- |
| [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) | The hub-and-spokes architecture and the experiences it enables. |
| [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) | What the hub owns and how its internal responsibilities fit together. |

Each page answers one focused question and links to deeper explanations where needed. Navigation includes published pages only. For installation and operating instructions, use the [user guides](https://github.com/leonapivato/ai-assistant/tree/main/docs/guide).

## Reviewing the design

The diagrams provide a shared basis for design review. Questions, corrections, and proposed changes can be recorded in [design-review issues](https://github.com/leonapivato/ai-assistant/issues?q=is%3Aissue%20label%3Adesign-review). Maintainers incorporate clarified explanations into the relevant pages; issues retain the discussion and development work.

Pages explain the intended design without maintaining per-feature implementation status. Substantive design changes and unresolved choices belong in linked issues and, where required, architectural decisions.

## Sources and authority

| Source | What it establishes |
| --- | --- |
| This wiki | Maintained explanations and diagrams of the intended system. |
| [Architecture decision records (ADRs)](https://github.com/leonapivato/ai-assistant/tree/main/docs/adr) | Architectural decisions, constraints, and rationale, including amendments. |
| [Code and tests](https://github.com/leonapivato/ai-assistant) | Evidence of implementation at the revision identified on a page. |
| [Issues](https://github.com/leonapivato/ai-assistant/issues) | Development work, unresolved decisions, and milestone status. |
| [User guides](https://github.com/leonapivato/ai-assistant/tree/main/docs/guide) | Installation and operating instructions. |

Collapsed source notes identify the decisions and any code revision used to inform an explanation. They provide evidence and context without turning these pages into a release checklist. The future vision does not override architectural decisions; unresolved design choices remain explicit.

The wiki links to ADRs; ADRs remain self-contained and do not depend on wiki content. Revising or agreeing with a wiki diagram does not amend an ADR or establish that a change has shipped.

<details>
<summary>Maintaining these notes</summary>

Use the [page template](https://github.com/leonapivato/ai-assistant/wiki/Page-template) for concept pages. It defines the reading layout, diagram conventions, and placement of supporting evidence.

The [maintainer guide](https://github.com/leonapivato/ai-assistant/wiki/Maintaining-the-wiki) explains how to continue this work, including the review workflow, source authority, and publishing process.

</details>
