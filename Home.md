[ai-assistant](https://github.com/leonapivato/ai-assistant) is a project building a personalized assistant around interchangeable language models, long-term memory, and tools. Its design centers on coordinating these parts to understand requests, gather information, and carry out work under explicit permissions.

This wiki explains the system through diagrams, plain-language descriptions, and worked examples. It is intended for readers exploring the architecture and contributors reviewing its design. No knowledge of earlier project discussions is assumed.

## Reading the system

Start with [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) for a map of the major components, their responsibilities, and where work and data live.

Each page answers one focused question and links to deeper explanations where needed. Navigation includes published pages only. For installation and operating instructions, use the [user guides](https://github.com/leonapivato/ai-assistant/tree/main/docs/guide).

## Reviewing the design

The diagrams provide a shared basis for design review. Questions, corrections, and proposed changes can be recorded in [design-review issues](https://github.com/leonapivato/ai-assistant/issues?q=is%3Aissue%20label%3Adesign-review). Maintainers incorporate clarified explanations into the relevant pages; issues retain the discussion and development work.

Main explanations describe implemented behavior at an identified code revision. Exploratory designs are labeled as proposals and kept separate from implementation diagrams. Agreed changes link to tracked work and any required architectural decision.

## Sources and authority

| Source | What it establishes |
| --- | --- |
| This wiki | Maintained explanations and diagrams. |
| [Architecture decision records (ADRs)](https://github.com/leonapivato/ai-assistant/tree/main/docs/adr) | Architectural decisions, constraints, and rationale, including amendments. |
| [Code and tests](https://github.com/leonapivato/ai-assistant) | Evidence of implementation at the revision identified on a page. |
| [Issues](https://github.com/leonapivato/ai-assistant/issues) | Development work, unresolved decisions, and milestone status. |
| [User guides](https://github.com/leonapivato/ai-assistant/tree/main/docs/guide) | Installation and operating instructions. |

Implementation explanations identify the inspected revision and date. They do not certify the behavior of a running deployment. Disagreements between implementation and architectural decisions are made explicit.

The wiki links to ADRs; ADRs remain self-contained and do not depend on wiki content. Revising or agreeing with a wiki diagram does not amend an ADR or establish that a change has shipped.

<details>
<summary>Maintaining these notes</summary>

Use the [page template](https://github.com/leonapivato/ai-assistant/wiki/Page-template) for concept pages. It defines the reading layout, diagram conventions, and placement of supporting evidence.

The [maintainer guide](https://github.com/leonapivato/ai-assistant/wiki/Maintaining-the-wiki) explains how to continue this work, including the review workflow, source authority, and publishing process.

</details>
