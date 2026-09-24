**What is this system?**

A being, and the ways it meets the world. The **hub** is the being: what persists whichever way you reach it, its memory, its understanding of you, its judgment about what it may do, and the work it carries on between conversations. The language model it reasons with is not the being. It is a faculty the hub uses and can exchange; what makes the assistant yours lives in the hub.

The being meets the world through two kinds of part. **Sensors** bring the world in, and **actuators** carry the being's decisions back out. You are part of that world: a conversation is how the being senses you and answers you.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eNqlkj1v2zAQQP8KQa-2FUuyJQhFADcdMhQZqhYewg4UebQJU6TBjwhGkP_esx0L6tpyIXh3790dwHcqnATaEKqMG8SB-0i-_2CW4Nm9MvrzAGRw3sgvnc8etRUmSW335OwSo7_JYvFI2hesa8EG58M99vzrKwafU3fFIko6QOye3j5hditi4nEC7W5tkSWLJWGUixiIs0RfrsFeVR3EAcAS4ewb-MCjdhYFZHlrejMIo8Xx6mH0EOMpNFm21_GQuqVwfWbAWX7Sb9g843rBQ9AhchuzQR91hkMzOvW0L_-iaU_uCOFv0_bp_00hng1cd1PamGYmO-AK5iF6rGpm-XpTQDcXzjjfzFZVvl6XUxCXuXFKqlzVIye7vKqqO1cXq7osphyO_sk9IFmO3GrDi5KP_cp1kcspt7tjteJKjNimrMp6HPNB4aCczgntwfdcy8t_fGcU_00PDB-MSlA8mcjox6WMp-jasxWYij4BRtJJ8gjfNN973n-GP_4AAi7uWA)

```mermaid
flowchart LR
    W["The world<br/>including you"] --> SN["Sensors"] --> HUB["Hub<br/>the being"] --> AC["Actuators"] --> W
    HUB -. "acts on its own<br/>between conversations" .-> HUB
    click HUB "https://github.com/leonapivato/ai-assistant/wiki/Hub"
    click SN "https://github.com/leonapivato/ai-assistant/wiki/Spokes"
    click AC "https://github.com/leonapivato/ai-assistant/wiki/Spokes"
    style HUB fill:#dbeafe,stroke:#2563eb,color:#172554
    style SN fill:#fdf2f8,stroke:#db2777,color:#831843
    style AC fill:#f0fdf4,stroke:#16a34a,color:#14532d
    style W fill:#f8fafc,stroke:#64748b,color:#0f172a
```

The loop is the point: what the hub does changes the world, and it senses the result. The dotted arrow is work the hub starts itself, such as updating its sources and learning from past conversations.

## Senses and hands today

| | Where it runs | Examples at this revision |
| --- | --- | --- |
| **Sensors** | Inside the hub | Reading your calendar, email and files; searching the web; a weather forecast |
| **Actuators** | Inside the hub | Sending an email; a booking integration (simulated, not a real provider) |
| **A conversation** | At the edge, in a spoke | Senses what you say and acts by writing the reply |

Where a part runs is a detail, not a kind. Today most senses and hands run inside the hub. A spoke is a separate program that connects to the hub from the edge, and the spokes that exist today (the command line, the browser, and voice) each carry a conversation. The [Spokes](https://github.com/leonapivato/ai-assistant/wiki/Spokes) page calls that combination a **client**: a sensor for the conversation and an actuator that writes to it, bound together.

**What makes a conversation different is authority, not mechanism.** What you say in a conversation carries your authority: it directs the assistant and answers its approval questions. Everything else it senses is outside content: it can inform a plan, but it cannot authorize the plan. An action planned over outside content asks you first, and a belief drawn from it waits for your confirmation (see [Outside-content lineage](https://github.com/leonapivato/ai-assistant/wiki/Outside-content-lineage)).

## Where to read

| Page | What you'll understand |
| --- | --- |
| [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) | The three routes into the system: the hub, the edge, and a request across both. |
| [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) | What the being owns, and what it does on its own between conversations. |
| [Spokes](https://github.com/leonapivato/ai-assistant/wiki/Spokes) | The sensors and actuators at the edge, and what connects to the hub today. |
| [Request lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle) | One request from a client through the hub and back, including questions and approvals. |
| [Task lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Task-lifecycle) | The stages a turn carries a goal through, and the retained goal they share. |
| [Understanding the request](https://github.com/leonapivato/ai-assistant/wiki/Understanding-the-request) | How the assistant reads what was said and ties it to a goal. |
| [Investigating the request](https://github.com/leonapivato/ai-assistant/wiki/Investigating-the-request) | How it gathers evidence before committing to a plan. |
| [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) | How a plan is generated from its inputs. |
| [Execution](https://github.com/leonapivato/ai-assistant/wiki/Execution) | Tool selection, permission and approval, and the reply's account of what happened. |

## Reading the pages

**Process pages** explain how work proceeds and carry one map at one level of detail. **Definition pages** explain what a term means, with an example. Each page names the application revision it was last checked against in its collapsed **Sources and verification** section; a page checked against an older revision may describe behavior that has since changed, and pages are rechecked when next needed rather than on a schedule.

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
