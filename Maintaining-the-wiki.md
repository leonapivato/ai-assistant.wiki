[Home](https://github.com/leonapivato/ai-assistant/wiki) → **Maintaining the wiki**

This guide lets a new contributor or assistant continue the wiki without access to earlier conversations. Read [Home](https://github.com/leonapivato/ai-assistant/wiki), the [page template](https://github.com/leonapivato/ai-assistant/wiki/Page-template), and the page being discussed before editing.

## Purpose and audience

Build a small, coherent handbook that helps readers understand and review the system. It is a public artifact for newcomers, contributors, and agents. Use neutral language, define terminology, and explain relationships that would otherwise require reconstructing the code. The wiki has two purposes: it represents the system's **overall design**, and it is the owner's high-level medium for communicating ideas to the agents that build it. So a page describes the design as intended: what the ratified decisions describe, and the owner's **direction** where it goes further than any decision. The prose does not say what is built or where the work stands; pictures mark unbuilt parts (dashed, "not yet implemented"), and each claim's status lives in the page's sources (below).

The wiki is not wired into dispatch. The owner brings a page up when they want to communicate through it; agents are not required to read it before working, and ADR changes do not owe wiki edits.

Direction is the owner's, given in conversation or on the page itself. Designs an agent is working out in detail are not wiki pages: they are draft pull requests carrying one file under `docs/proposals/` in the application repository (`CONTRIBUTING.md` → "A proposal is a draft PR that becomes its ADR"), which cite the wiki pages they build on and become ADRs when accepted.

## Working with the owner

1. Refine existing pages before choosing missing topics. Work in coherent batches of a focused page, its definitions, and their navigation. Consult governing ADRs, their amendments and the code at `main` to ground the explanation.
1. **Currency is lazy.** A page is rechecked when it is next read or edited for a purpose, not on a schedule. When you touch a page, recheck the claims you touch against the ADRs and code at the current revision, update their status in the sources, and update its inspected revision; do not leave a page claiming a revision it was not actually checked against. Other pages keep their older revision until someone needs them.
2. Follow the page template: a question, a short answer, a picture where one helps, and only the sections that add something.
3. Publish the requested page or revision, link it in the conversation, and show the diagram when it helps the review. Routine authorized wiki edits do not need another approval round.
4. The owner gives ideas and corrections in ordinary language; the assistant edits the diagrams. Do not require the owner to use an editor or manipulate diagram source.
5. Incorporate feedback into the maintained pages. Make routine editorial, example, and navigation decisions independently. Ask focused questions when preferences materially affect the result or the sources leave a substantive design choice unresolved. Clearly separate explanatory corrections from proposals to change the system.

Avoid accumulating noise: no conversation transcripts, speculative page lists, milestone tables, or repeated workflow instructions in concept pages. Link deeper explanations instead of duplicating them. The template owns presentation conventions, including breadcrumbs, descriptive navigation, readable diagrams, larger-view links, and collapsed evidence. When publishing a new concept page, register its primary parent and add it to that parent’s **Explore deeper** section (or Home’s reading entry points). Link related concepts in the prose where useful; each topic has a primary home rather than being repeated across pages.

## Page structure and navigation

Use a small reading hierarchy, not an exhaustive component taxonomy. Home branches into three pages: Hub explains the assistant itself, Sensors what brings the world in, and Actuators how decisions go out. A walkthrough's parent identifies where readers find it, not a component that contains it. Pictures are Mermaid by default; a page may use a drawn SVG in `images/` where Mermaid's layout cannot show the idea (Home and Sensors do). Keep an SVG's labels and alt text in step with its page.

The primary-parent map below is the maintained navigation structure. Each published page except Home has exactly one parent. Cross-links do not change that parent.

| Page | Primary parent |
| --- | --- |
| Home | — |
| Hub | Home |
| Sensors | Home |
| External sensors | Sensors |
| Push | External sensors |
| Internal sensors | Sensors |
| Channels | Hub |
| Activations | Hub |
| Controller | Hub |
| Memory | Hub |
| Episodes | Memory |
| Understanding an activation | Controller |
| Recall | Controller |
| Stories | Memory |
| Riverside example | Controller |
| Place window | Understanding an activation |
| Episode window | Understanding an activation |
| User's point of view | Understanding an activation |
| Sense of now | Understanding an activation |
| User profile | Understanding an activation |
| Planning | Controller |
| Planner inputs | Planning |
| Goal and current context | Planner inputs |
| Supplied evidence | Planner inputs |
| Advertised capability names | Planner inputs |
| Shown files | Planner inputs |
| Plan generation | Planning |
| Action plan | Plan generation |
| Read request | Planning |
| Authorizing | Controller |
| Permission and approval | Authorizing |
| Permission decision | Permission and approval |
| Confirmation | Permission and approval |
| Outside-content lineage | Authorizing |
| Web search authorization | Authorizing |
| Query composition | Web search authorization |
| Search bounds | Web search authorization |
| Acting | Controller |
| Tool selection | Acting |
| Read servicing | Acting |
| Empty read facts | Read servicing |
| Digesting | Controller |
| Model calls | Controller |
| Concurrent activations | Controller |
| Actuators | Home |
| Page template | Home |
| Maintaining the wiki | Home |

Redirect stubs are left where pages used to be, so that links from issues, milestones and older pages still land: `Understanding-the-request-proposed-design` and `Understanding-an-activation-proposed-design` (earlier proposal pages), `Spokes` and `System-overview` (moved), and `Execution`, `Request-lifecycle`, `Task-lifecycle`, `Understanding-the-request`, `Investigating-the-request`, `Plan-revision` and `Parked-lookup` (retired on 2026-09-27, when the controller's phases replaced the turn-based pipeline), `Closing` (retired on 2026-10-05, when the report became planning's last round), and `Channel-window` (renamed `Place-window` on 2026-10-09, because the window belongs to the place). They are not concept pages and are excluded from the primary-parent map.

Breadcrumbs follow the parent chain. **Explore deeper** lists direct children and says what each one answers. **Related pages** connects other branches. A page's parent is its primary explanatory home, not a restriction on which maps may link to it. Home keeps maintenance guidance separate from the system's reading entry points. Do not create empty pages to fill out the hierarchy; a placeholder the owner asks for says so in one line.

Keep a short explanation beside a map so readers can follow it without opening every link, and do not turn a responsibility or input map's arrows into an invented sequence. Create a page for a term only when it resolves a meaningful ambiguity or serves several explanations, not for every label.

Before publishing, check that every page is registered, each parent exists, every parent chain reaches Home without a cycle, breadcrumbs match the chain, and child links match the map. Check that cross-links resolve, but allow them in either direction. GitHub does not enforce this structure.

Review the structure with two reading tasks: can a reader locate who owns a responsibility, and can they follow a request across the relevant parts? Use the home-device example to check both. Keep the Hub page focused on how its responsibilities fit together; create a deeper page only when it answers a distinct question. Review these routes with the owner before expanding the subsystem tree.

## Authority and design changes

The wiki is the canonical home for these explanations, editable diagrams, and the owner's high-level direction. ADRs govern architectural decisions and bind the code; code and tests substantiate implementation; issues own work and evidence, while native GitHub milestones and their linked acceptance issues own agreed delivery scope and acceptance status. The [planning reset (#2518)](https://github.com/leonapivato/ai-assistant/issues/2518) retires legacy milestone plans across all tracks; preserve those records as history, not current dispatch authority. Do not create provisional replacement milestones before their definitions are agreed. Consult relevant ADR amendments and identify the inspected implementation revision. A wiki page is not sufficient authority for an implementation change. Where a page's direction goes beyond or against a ratified ADR, the ADR binds until it is superseded; the direction is work to turn into a proposal and an ADR, not a licence to implement.

ADRs must remain self-contained and must not depend on mutable wiki content. If a diagram is necessary to an ADR's decision, include it in that ADR under its normal review process.

Describe the design, not its progress. The body carries no status legends and no "today" or "not built" wording; the picture's dashed parts and the sources carry status. In the sources, give each claim one of three statuses:

| Status | Meaning |
| --- | --- |
| **Built** | Ratified and implemented at the inspected revision; cite the ADR clause and the code. |
| **Ratified, not built** | An accepted ADR decides it; the code at the inspected revision does not do it yet. |
| **Direction, not ratified** | The owner's intent; no ADR decides it yet. Cite the owner's ruling (issue or date). |

Where the code contradicts a ratified decision, say so in the sources. Detailed proposals are draft pull requests under `docs/proposals/`; unresolved decisions and rulings go in focused issues labeled `design-review`. A diagram the owner agrees with does not amend an ADR or demonstrate that a feature shipped.

**Owner's rulings.** 2026-09-23: the earlier future-vision framing and the proposal pages it allowed are withdrawn; the Phase 1 proposal that lived here moved to [#2544](https://github.com/leonapivato/ai-assistant/issues/2544) and ADR-0276. 2026-09-25: pages represent the design overall, with no build status in the prose; pictures mark unbuilt parts. 2026-09-26: the wiki is also the owner's medium for communicating direction to agents, and it is not wired into dispatch.

## Publishing

The wiki has its own Git repository:

```text
https://github.com/leonapivato/ai-assistant.wiki.git
```

Clone it separately from the application repository. Inspect local changes and pull before editing, preserve others' work, commit explicit page paths, and push to the wiki's default branch. Verify publication. Do not force-push over concurrent edits.

Wiki changes stay in this repository; do not automatically copy pages into the application's `docs/`, change agent instructions, or create an application PR. Wiki edits do not move the application's `main` branch or require its gates and rebases. Changes to application code, ADRs, or repository instructions follow that repository's existing process.

For every revision, verify the changed explanation against the relevant ADRs, their amendments and supersessions, and the code. Record the inspected application revision and each claim's status in the page's sources, and make conflicts between a decision and the code explicit. After publishing, verify that the live wiki contains the checked revision.

Before publishing, check Markdown, page links, evidence references, and diagram syntax. Check visual rendering when a renderer is available, and distinguish that from checking Markdown output alone. Click modified diagram links and confirm that the expected explanation is visible; a changed URL alone does not verify the landing. Regenerate any larger-view link from the exact Mermaid source whenever the diagram changes.

## Continuing in a new session

Read the live wiki to establish what exists; Git history holds prior revisions. Use the owner's latest request to choose the next edit. Review the overview's three routes before adding detail. The [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) is the parent of the hub's workflow, and its page describes only the chooser: how it decides which phase is due and when processing ends, never what a phase does. Each phase (Recall, Understanding an activation, Planning, Authorizing, Acting, Digesting) is its direct child, alongside Model calls, Concurrent activations and Stories. Episodes sit under Memory, a placeholder for now. A phase page states only what the owner has agreed; what the direction leaves to a phase's design stays in its `design-review` issue ([#2593](https://github.com/leonapivato/ai-assistant/issues/2593) and its neighbours), not on the page. The detailed pages under Planning, Authorizing and Acting explain ratified mechanisms; where the controller direction would change one, the page's sources say so. Do not pre-create a full subsystem tree. Publish navigation links only for pages that exist.

The owner's original planner questions concerned when more information is requested, how reads and actions differ, where permissions apply, what permits revision, and what stops the loop. Preserve these questions as motivation when developing those explanations; recheck implementation rather than inheriting earlier answers as facts.

## Related guidance

| Page | What you’ll understand |
| --- | --- |
| [Page template](https://github.com/leonapivato/ai-assistant/wiki/Page-template) | How to structure a page, its diagram, and its navigation. |
