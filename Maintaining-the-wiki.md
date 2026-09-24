[Home](https://github.com/leonapivato/ai-assistant/wiki) → **Maintaining the wiki**

This guide lets a new contributor or assistant continue the wiki without access to earlier conversations. Read [Home](https://github.com/leonapivato/ai-assistant/wiki), the [page template](https://github.com/leonapivato/ai-assistant/wiki/Page-template), and the page being discussed before editing.

## Purpose and audience

Build a small, coherent handbook that helps readers understand and review the system. It is a public artifact for newcomers, contributors, and agents. Use neutral language, define terminology, and explain relationships that would otherwise require reconstructing the code. The wiki is also the owner's learning workspace. Its framing is **current design**: explain the system as the code on `main` implements it, at the revision each page names. Where a ratified decision goes further than the code, say so in the page's sources rather than describing the decision as if it ran. Proposals, open design choices and future directions do not get pages. A design under discussion is a draft pull request carrying one file under `docs/proposals/` in the application repository (`CONTRIBUTING.md` → "A proposal is a draft PR that becomes its ADR"); it cites the wiki pages it would change and becomes the ADR when accepted. A wiki page links to an issue or ADR where a reader needs the pointer, never to a proposal.

## Working with the owner

1. Refine existing pages before choosing missing topics. Work in coherent batches of a focused page, its definitions, and their navigation. Consult governing ADRs, their amendments and the code at `main` to ground the explanation.
1. **Currency is lazy.** A page is rechecked against `main` when it is next read or edited for a purpose, not on a schedule. When you touch a page, recheck the claims you touch against the current revision and update its inspected revision; do not leave a page claiming a revision it was not actually checked against. Other pages keep their older revision until someone needs them.
2. On process pages, maintain a concise explanation and a main Mermaid diagram at one level of detail. On definition pages, give a direct definition and a concrete example; no process map is required. Follow the page template for layout and supporting evidence.
3. Publish the requested page or revision, link it in the conversation, and show the diagram when it helps the review. Routine authorized wiki edits do not need another approval round.
4. The owner gives ideas and corrections in ordinary language; the assistant edits the diagrams. Do not require the owner to use an editor or manipulate diagram source.
5. Incorporate feedback into the maintained pages. Make routine editorial, example, and navigation decisions independently. Ask focused questions when preferences materially affect the result or the sources leave a substantive design choice unresolved. Clearly separate explanatory corrections from proposals to change the system.

Avoid accumulating noise: no conversation transcripts, speculative page lists, milestone tables, or repeated workflow instructions in concept pages. Link deeper explanations instead of duplicating them. The template owns presentation conventions, including breadcrumbs, descriptive navigation, readable diagrams, larger-view links, and collapsed evidence. When publishing a new concept page, register its primary parent and add it to that parent’s **Explore deeper** section (or Home’s reading entry points). Link related concepts in the prose where useful; each topic has a primary home rather than being repeated across pages.

## Page structure and navigation

Use a small reading hierarchy, not an exhaustive component taxonomy. Home branches into three pages: Hub explains the assistant itself, Sensors what brings the world in, and Actuators how decisions go out. A walkthrough's parent identifies where readers find it, not a component that contains it. Home's picture is a drawn SVG (`images/home-map.svg`), the one exception to the Mermaid-map convention; update it when the Sensors or Actuators lists change.

The primary-parent map below is the maintained navigation structure. Each published page except Home has exactly one parent. Cross-links do not change that parent.

| Page | Primary parent |
| --- | --- |
| Home | — |
| Hub | Home |
| Sensors | Home |
| Actuators | Home |
| Planning | Hub |
| Planner inputs | Planning |
| Goal and current context | Planner inputs |
| Supplied evidence | Planner inputs |
| Advertised capability names | Planner inputs |
| Shown files | Planner inputs |
| Empty read facts | Planner inputs |
| Plan generation | Planning |
| Action plan | Plan generation |
| Read servicing | Planning |
| Read request | Read servicing |
| Web search authorization | Read servicing |
| Query composition | Web search authorization |
| Outside-content lineage | Web search authorization |
| Parked lookup | Web search authorization |
| Search bounds | Web search authorization |
| Plan revision | Planning |
| Execution | Hub |
| Tool selection | Execution |
| Permission and approval | Execution |
| Permission decision | Permission and approval |
| Confirmation | Permission and approval |
| Request lifecycle | Hub |
| Task lifecycle | Request lifecycle |
| Understanding the request | Task lifecycle |
| Investigating the request | Task lifecycle |
| Page template | Home |
| Maintaining the wiki | Home |

`Understanding-the-request-proposed-design` and `Understanding-an-activation-proposed-design` are redirect stubs left where proposal pages used to be, so that links from issues and milestones still land; they are not concept pages and are excluded from the primary-parent map.

Breadcrumbs follow the parent chain. **Explore deeper** lists direct children, including definitions, and describes whether the destination explains a process or a term. **Related pages** connects other branches. A definition's parent is its primary explanatory home, not a restriction on which maps may link to it. Home keeps maintenance guidance separate from the system's reading entry points. Do not create empty pages to fill out the hierarchy.

Use two reading formats: process pages answer how work proceeds, and definition pages answer what a term means. Existing responsibility and input maps remain useful overview pages; do not turn their arrows into an invented sequence. A linked process expands an activity; a linked definition explains a term and shows an example. Keep a short explanation beside the original map so readers can understand its flow without opening every link. Create a definition when it resolves a meaningful ambiguity or serves several explanations, rather than making a separate page for every label.

Before publishing, check that every page is registered, each parent exists, every parent chain reaches Home without a cycle, breadcrumbs match the chain, and child links match the map. Check that cross-links resolve, but allow them in either direction. GitHub does not enforce this structure.

Review the structure with two reading tasks: can a reader locate who owns a responsibility, and can they follow a request across the relevant parts? Use the home-device example to check both. Keep the Hub page focused on how its responsibilities fit together; create a deeper page only when it answers a distinct question. Review these routes with the owner before expanding the subsystem tree.

## Authority and design changes

The wiki is the canonical home for these explanations and editable diagrams. ADRs govern architectural decisions; code and tests substantiate implementation; issues own work and evidence, while native GitHub milestones and their linked acceptance issues own agreed delivery scope and acceptance status. The [planning reset (#2518)](https://github.com/leonapivato/ai-assistant/issues/2518) retires legacy milestone plans across all tracks; preserve those records as history, not current dispatch authority. Do not create provisional replacement milestones before their definitions are agreed. Consult relevant ADR amendments and identify the inspected implementation revision. A wiki page is an orientation aid, not sufficient authority for an implementation change.

ADRs must remain self-contained and must not depend on mutable wiki content. If a diagram is necessary to an ADR's decision, include it in that ADR under its normal review process.

Describe the implemented behavior. Where a governing ADR requires something the code at the inspected revision does not do, record the gap in the page's sources; do not describe the decision as if it ran, and do not maintain per-feature status legends in the body. Substantive proposals are draft pull requests under `docs/proposals/`; unresolved decisions and rulings go in focused issues labeled `design-review`. Neither lives in a wiki page. A diagram the owner agrees with does not amend an ADR or demonstrate that a feature shipped.

**Owner's ruling, 2026-09-23:** the wiki is strictly current design. The earlier future-vision framing and the proposal pages it allowed are withdrawn; the Phase 1 proposal that lived here moved to [#2544](https://github.com/leonapivato/ai-assistant/issues/2544) and ADR-0276.

## Publishing

The wiki has its own Git repository:

```text
https://github.com/leonapivato/ai-assistant.wiki.git
```

Clone it separately from the application repository. Inspect local changes and pull before editing, preserve others' work, commit explicit page paths, and push to the wiki's default branch. Verify publication. Do not force-push over concurrent edits.

Wiki changes stay in this repository; do not automatically copy pages into the application's `docs/`, change agent instructions, or create an application PR. Wiki edits do not move the application's `main` branch or require its gates and rebases. Changes to application code, ADRs, or repository instructions follow that repository's existing process.

For every revision, verify the changed explanation against the relevant ADRs, their amendments and supersessions, and the code. Record the inspected application revision in the page's sources and make conflicts between a decision and the code explicit. After publishing, verify that the live wiki contains the checked revision.

Before publishing, check Markdown, page links, evidence references, and diagram syntax. Check visual rendering when a renderer is available, and distinguish that from checking Markdown output alone. Click modified diagram links and confirm that the expected explanation is visible; a changed URL alone does not verify the landing. Regenerate any larger-view link from the exact Mermaid source whenever the diagram changes.

## Continuing in a new session

Read the live wiki to establish what exists; Git history holds prior revisions. Use the owner's latest request to choose the next edit. Review the overview’s three routes before adding detail. Planning and Execution are direct children of Hub. Planning gives the map of capability awareness, evidence gathering, and revision, with Planner inputs, Plan generation, Read servicing, and Plan revision as direct children. Execution owns handling the final plan, including the zero-step reply, tool selection, permissions, progress through steps, and reporting. Their detailed maps use matching handoff labels and links to connect the phases. Request lifecycle follows the handoffs across the hub's boundary. Keep those questions distinct when reviewing the value of Request lifecycle. Do not pre-create a full subsystem tree. Publish navigation links only for pages that exist.

The owner's original planner questions concerned when more information is requested, how reads and actions differ, where permissions apply, what permits revision, and what stops the loop. Preserve these questions as motivation when developing those explanations; recheck implementation rather than inheriting earlier answers as facts.

## Related guidance

| Page | What you’ll understand |
| --- | --- |
| [Page template](https://github.com/leonapivato/ai-assistant/wiki/Page-template) | How to structure a page, its diagram, and its navigation. |
