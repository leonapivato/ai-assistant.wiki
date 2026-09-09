# Understanding the system

These notes explain how the AI assistant works, using diagrams, plain-language explanations, and concrete examples. They also serve as our shared workspace for reviewing its design.

## Reading the system

Start with the system overview to understand the major parts and their responsibilities. Follow a request through the system, then explore the planner loop, memory and learning, and background work in more detail.

Each page answers one focused question. Navigation links are added as pages are published.

## Reviewing the design

You give feedback in conversation; I revise the explanations and diagrams here. The maintained page captures the resulting understanding. Discussion transcripts and task lists stay out of the notes.

Implemented behavior and proposed changes are clearly distinguished. A proposal shown during review is labeled separately from the implementation diagram. Agreed changes that require development are linked to tracked work and any required architectural decision.

## Sources and authority

| Source | What it establishes |
| --- | --- |
| This wiki | Our maintained explanations and diagrams. |
| [Architecture decision records](https://github.com/leonapivato/ai-assistant/tree/main/docs/adr) | Architectural decisions, constraints, and rationale, including amendments. |
| [Code and tests](https://github.com/leonapivato/ai-assistant) | Evidence of implementation at the revision identified on a page. |
| [Issues](https://github.com/leonapivato/ai-assistant/issues) | Development work, unresolved decisions, and milestone status. |
| [User guides](https://github.com/leonapivato/ai-assistant/tree/main/docs/guide) | Installation and operating instructions. |

Implementation explanations identify the inspected revision and date. They do not certify the behavior of a running deployment. Disagreements between implementation and architectural decisions are made explicit.

The wiki links to ADRs; ADRs remain self-contained and do not depend on wiki content. Revising or agreeing with a wiki diagram does not amend an ADR or establish that a change has shipped.
