## What is this system?

A personal assistant that remembers its user and acts for them. Its core is the **hub**, the assistant's brain. Every device the user has reaches the same hub. It holds the assistant's memory, its understanding of the user, the permissions that govern what it may do, and the work it carries on between conversations.

The hub connects to the world through **sensors**, which bring the world in, and **actuators**, which carry the hub's decisions out. Between them and the rest of the hub are **[channels](https://github.com/leonapivato/ai-assistant/wiki/Channels)**, the media the hub holds that carry all input in and all output out. A conversation with the user works both ways: it brings in what the user says, and carries the reply back out.

![The hub at the centre of the world. Sensors bring in the web, a calendar, email and files, and a weather forecast; actuators carry out an email it sends and a booking it makes; the user, in a conversation, is both.](images/home-map.svg)

## Where to read

| Page | What you'll understand |
| --- | --- |
| [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) | The assistant itself: what it owns, how it handles a request, and what it does between conversations. |
| [Sensors](https://github.com/leonapivato/ai-assistant/wiki/Sensors) | What a sensor is, and its two kinds: inside the hub and outside it. |
| [Actuators](https://github.com/leonapivato/ai-assistant/wiki/Actuators) | How decisions leave the hub, and the permission every action passes. |

<details>
<summary>Sources and verification</summary>

Checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-23. The picture's contents are sourced on the Sensors and Actuators pages.

</details>

<details>
<summary>About this wiki</summary>

This wiki explains the system's design: what the ratified decisions describe, and the owner's direction where it goes further. Pictures mark the parts not yet built; each page's sources say what is built, ratified, or direction only, and the revision it was checked against. Detailed proposals are draft pull requests under `docs/proposals/`, not wiki pages.

| Source | What it holds |
| --- | --- |
| [ADRs](https://github.com/leonapivato/ai-assistant/tree/main/docs/adr) | Decisions and their reasons. They bind the code; the wiki explains them but never amends them. |
| [Code and tests](https://github.com/leonapivato/ai-assistant) | What actually runs. |
| [Issues](https://github.com/leonapivato/ai-assistant/issues) and [milestones](https://github.com/leonapivato/ai-assistant/milestones) | Open work, and agreed delivery scope. |
| [User guides](https://github.com/leonapivato/ai-assistant/tree/main/docs/guide) | Installing and operating the assistant. |

Editing the wiki? Use the [page template](https://github.com/leonapivato/ai-assistant/wiki/Page-template) and the [maintainer guide](https://github.com/leonapivato/ai-assistant/wiki/Maintaining-the-wiki).

</details>
