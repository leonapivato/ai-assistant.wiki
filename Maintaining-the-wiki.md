[Home](https://github.com/leonapivato/ai-assistant/wiki) → **Maintaining the wiki**

This guide lets a new contributor or assistant continue the wiki without access to earlier conversations. Read [Home](https://github.com/leonapivato/ai-assistant/wiki), the [page template](https://github.com/leonapivato/ai-assistant/wiki/Page-template), and the page being discussed before editing.

## Purpose and audience

Build a small, coherent handbook that helps readers understand and review the system. It is a public artifact for newcomers, contributors, and agents. Use neutral language, define terminology, and explain relationships that would otherwise require reconstructing the code. The wiki is also the owner's learning and design-review workspace. Its framing is future vision: explain the intended system and the user experiences it should enable. Home states that this is not a guide to current feature availability; do not repeat status labels throughout the pages.

## Working with the owner

1. Work on one focused page at a time. Consult governing ADRs, relevant code, and the owner's design direction to ground the explanation.
2. Maintain a concise explanation and a main Mermaid diagram. Follow the page template for layout and supporting evidence.
3. Publish the requested page or revision, link it in the conversation, and show the diagram when it helps the review. Routine authorized wiki edits do not need another approval round.
4. The owner gives ideas and corrections in ordinary language; the assistant edits the diagrams. Do not require the owner to use an editor or manipulate diagram source.
5. Incorporate feedback into the maintained page. Clearly separate explanatory corrections from proposals to change the system. Refine the page before expanding into other subjects.

Avoid accumulating noise: no conversation transcripts, speculative page lists, milestone tables, or repeated workflow instructions in concept pages. Link deeper explanations instead of duplicating them. The template owns presentation conventions, including breadcrumbs, descriptive navigation, readable diagrams, larger-view links, and collapsed evidence. When publishing a new concept page, add it to its parent’s exploration section. Link related concepts in the prose where useful; each topic has a primary home rather than being repeated across pages.

## Authority and design changes

The wiki is the canonical home for these explanations and editable diagrams. ADRs govern architectural decisions; code and tests substantiate implementation; issues own work and status. Consult relevant ADR amendments and identify the inspected implementation revision. A wiki page is an orientation aid, not sufficient authority for an implementation change.

ADRs must remain self-contained and must not depend on mutable wiki content. If a diagram is necessary to an ADR's decision, include it in that ADR under its normal review process.

Describe intended behavior under Home's future-vision framing. Do not maintain implementation-status legends or per-feature availability notes in concept pages. Keep unresolved design choices and conflicts with governing ADRs explicit. Track substantive proposals and unresolved decisions in focused issues labeled `design-review`; link required implementation work and ADRs. Owner agreement on a diagram does not itself amend an ADR or demonstrate that a feature shipped.

## Publishing

The wiki has its own Git repository:

```text
https://github.com/leonapivato/ai-assistant.wiki.git
```

Clone it separately from the application repository. Inspect local changes and pull before editing, preserve others' work, commit explicit page paths, and push to the wiki's default branch. Verify publication. Do not force-push over concurrent edits.

Wiki changes stay in this repository; do not automatically copy pages into the application's `docs/`, change agent instructions, or create an application PR. Wiki edits do not move the application's `main` branch or require its gates and rebases. Changes to application code, ADRs, or repository instructions follow that repository's existing process.

Before publishing, check Markdown, page links, evidence references, and diagram syntax. Check visual rendering when a renderer is available, and distinguish that from checking Markdown output alone. Regenerate any larger-view link from the exact Mermaid source whenever the diagram changes.

## Continuing in a new session

Read the live wiki to establish what exists; Git history holds prior revisions. Use the owner's latest request to choose the next edit. The intended progression is system overview, hub, request lifecycle, planner loop, memory and learning, then background work. Planner detail can split into gathering information, permissions and actions, and revision and stopping when needed. Publish navigation links only for pages that exist.

The owner's original planner questions concerned when more information is requested, how reads and actions differ, where permissions apply, what permits revision, and what stops the loop. Preserve these questions as motivation when developing those explanations; recheck implementation rather than inheriting earlier answers as facts.

## Related guidance

| Page | What you’ll understand |
| --- | --- |
| [Page template](https://github.com/leonapivato/ai-assistant/wiki/Page-template) | How to structure a page, its diagram, and its navigation. |
