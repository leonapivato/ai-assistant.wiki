**What is this system?**

An assistant and the ways it meets the world. The **hub** is the assistant itself: every device reaches the same hub, which holds the assistant's memory, its understanding of you, its judgment about what it may do, and the work it continues between conversations.

The hub meets the world through **sensors**, which bring the world in, and **actuators**, which carry its decisions out. You are part of that world.

![The hub at the centre of the world. Sensors bring in the web, your calendar, email and files, and a weather forecast; actuators carry out an email it sends and a booking it makes; you, in a conversation, are both.](images/home-map.svg)

## Where to read

| Page | What you'll understand |
| --- | --- |
| [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) | The assistant itself: what it owns, how it handles a request, and what it does between conversations. |
| [Sensors](https://github.com/leonapivato/ai-assistant/wiki/Sensors) | What brings the world in, and why only a conversation carries your authority. |
| [Actuators](https://github.com/leonapivato/ai-assistant/wiki/Actuators) | How decisions leave the hub, and the permission every action passes. |

## Reading the pages

**Process pages** explain how work proceeds, with one map. **Definition pages** define a term, with an example. Each page's collapsed **Sources and verification** names the revision it was checked against. Pages are rechecked only when next needed, so an older one may be out of date.

<details>
<summary>Sources and verification</summary>

Checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-23. The picture names the sensors and actuators listed, with their sources, on the Sensors and Actuators pages. It is a drawn SVG (`images/home-map.svg`), not a Mermaid map; update it when those lists change.

</details>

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
