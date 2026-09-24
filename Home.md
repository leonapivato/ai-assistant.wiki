**What is this system?**

An assistant and the ways it meets the world. The **hub** is the assistant itself: every device reaches the same hub, which holds the assistant's memory, its understanding of you, its judgment about what it may do, and the work it continues between conversations. The language model is only how the hub reasons, and can be swapped.

The hub meets the world through **sensors**, which bring the world in, and **actuators**, which carry its decisions out. You are part of that world.

## The map

![The hub at the centre of the world. Sensors bring in the web, your calendar, email and files, and a weather forecast; actuators carry out an email it sends and a booking it makes; you, in a conversation, are both.](images/home-map.svg)

Pink arrows bring the world in; green arrows carry decisions out. What the assistant does changes the world it senses. Between conversations the hub also works on its own, updating its sources and learning from past conversations.

## Sensors and actuators today

| | Where it runs | Examples at this revision |
| --- | --- | --- |
| **Sensors** | Inside the hub | Reading your calendar, email and files; searching the web; a weather forecast |
| **Actuators** | Inside the hub | Sending an email; a booking integration (simulated, not a real provider) |
| **A conversation** | At the edge, in a spoke | Senses what you say and acts by writing the reply |

Most run inside the hub. A **spoke** is a separate program that connects from the edge; today's spokes (command line, browser, voice) each carry a conversation, which the [Spokes](https://github.com/leonapivato/ai-assistant/wiki/Spokes) page calls a **client**.

**A conversation carries authority.** What you say directs the assistant and answers its approval questions. Everything else it senses is outside content: it can inform a plan but not authorize one, so an action planned over it asks you first and a belief drawn from it waits for your confirmation. [Outside-content lineage](https://github.com/leonapivato/ai-assistant/wiki/Outside-content-lineage) has the details and the one exception, web search.

## Where to read

| Page | What you'll understand |
| --- | --- |
| [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) | The three routes into the system: the hub, the edge, and a request across both. |
| [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) | What the assistant itself owns, and the work it does between conversations. |
| [Spokes](https://github.com/leonapivato/ai-assistant/wiki/Spokes) | The sensors and actuators at the edge, and what connects to the hub today. |
| [Request lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle) | One request from a client through the hub and back, including questions and approvals. |
| [Task lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Task-lifecycle) | The stages a turn carries a goal through, and the retained goal they share. |
| [Understanding the request](https://github.com/leonapivato/ai-assistant/wiki/Understanding-the-request) | How the assistant reads what was said and ties it to a goal. |
| [Investigating the request](https://github.com/leonapivato/ai-assistant/wiki/Investigating-the-request) | How it gathers evidence before committing to a plan. |
| [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) | How a plan is generated from its inputs. |
| [Execution](https://github.com/leonapivato/ai-assistant/wiki/Execution) | Tool selection, permission and approval, and the reply's account of what happened. |

## Reading the pages

**Process pages** explain how work proceeds, with one map. **Definition pages** define a term, with an example. Each page's collapsed **Sources and verification** names the revision it was checked against. Pages are rechecked only when next needed, so an older one may be out of date.

<details>
<summary>Sources and verification</summary>

Checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-23.

- Sensors in the hub: the calendar, email and file readers in `src/ai_assistant/readers/`; web search and the forecast in `src/ai_assistant/tools/` (they only read, so this page counts them as senses although the code files them as tools). The forecast is a reference provider (ADR-0260 §12).
- Actuators in the hub: `send_email` and the simulated booking provider (ADR-0273 §7: it "reaches no system outside the deployment, moves no money").
- Spokes: [ADR-0094](https://github.com/leonapivato/ai-assistant/blob/main/docs/adr/0094-client-sensor-and-actuator-are-profiles-of-one-spoke.md) names client, sensor and actuator as capability profiles, not types, and rules that "no rule may be conditioned on which profile name … is applied to a spoke". This page reads the client profile as a conversation sensor plus a conversation actuator; the ADR's vocabulary keeps "client" as its own name for that bundle. No standalone sensor or actuator spoke exists at this revision.
- Authority: outside-content lineage and the confirmation rule for beliefs derived over outside content, as described on the Outside-content lineage page. Web search to the configured provider is the one call that runs without asking; see that page.
- Background work: the hub's scheduled jobs, as described on the Hub page.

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
