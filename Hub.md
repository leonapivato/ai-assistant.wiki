[Home](https://github.com/leonapivato/ai-assistant/wiki) → **Hub**

**What does the hub own, and how does it keep the assistant working across interactions?**

The hub is the assistant's resident service. It brings together the work requested through spokes, the information the assistant keeps, and the work that continues between conversations. One running hub owns one data directory: the place where its durable records live.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eNpVkMFqwzAMhl9F-Ly-wBiDNj0UcswOhXkHxVYTE8cKjk0ope9euSlk1U3___2S0E0ZtqQ-QV08L6bHmODnqANINb9aNRMPNGv1B1-73TfsdVi9ObddxKmHk0Cn3AqxGqX2olXeUUiAxtC85avicEiRvaf4FjqIdUAzdJFzsLBwHEqspOp_1FM4b0K1Dq4lXQdePNmOAGVAJMPRzm87XvC5XIETts67dN1uXEEKVgf1AWqkOKKz5Tk3rVJPI2lptLJ0weyTVveCYU7cXIMRK8VMouTJYqKjQ3nR-JLvDyGBbAE)

```mermaid
flowchart TD
    S["Spokes"] <--> A

    subgraph H["Hub"]
        A["Client access"] <--> C["Controller"]
        B["Background work"] --> K
        B --> X
        C <--> K["Knowledge and records"]
        C <--> X["Capability access"]
    end
```

The boxes inside the hub group the hub's responsibilities. Arrows show requests, results, and access to shared information. They are not a step-by-step request flow or separate services. Optional capabilities and background jobs depend on configuration.

## Responsibilities

| Part | What it owns or coordinates |
| --- | --- |
| **Client access** | Accepts admitted spoke connections, exposes the hub's operations, and carries requests, responses, and deliveries over those connections. |
| **[Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller)** | Takes each activation through its phases, such as understanding it, planning, checking permission, executing and composing an answer, and decides by rules which phase runs next. This is where the assistant's workflow lives. |
| **Knowledge and records** | Keeps memories and preferences, conversation history, stored plans, grants, notifications, and records of decisions and outcomes. These have their own retention and deletion rules. |
| **Capability access** | Connects the workflow to configured information sources, language models, and tools. Reading, disclosure, and action follow the rules applicable to each capability. |
| **Background work** | Starts configured operations between interactions, including source updates, learning from conversations, notification reconsideration, and maintenance. It runs outside any activation, reading sources through capability access and writing to the hub's records. |

**Shared state stays with the hub.** Spokes present and submit information; they do not open the hub's stores or keep the authoritative copy of the assistant's history. A gateway may keep a browser session, but closing that session does not remove the conversation held by the hub.

**Ownership does not mean everything runs on the hub's machine.** A configured model provider or external service may run elsewhere. The hub coordinates access to it and applies the relevant disclosure and permission rules. The assistant's durable records remain in the hub's data directory.

**Durable records and live work are different.** Retaining a conversation or a plan does not guarantee that every interrupted operation can resume after a restart. Each operation needs rules for what can safely resume and how to handle an uncertain outcome.

The hub's lifetime spans interactions: it prepares its state before accepting requests, keeps configured background work running between them, and closes work and stores in an orderly shutdown. Its availability is managed independently of any client session.

## Example

You connect a calendar source and later close the browser. While the hub remains running, a configured background job can still update the assistant's calendar information. The job reads the source through capability access and keeps the resulting information in the hub's records.

When you return through a client, a request can use that updated context. The browser did not have to stay open to perform the update or preserve its result.

## Explore deeper

| Page | What you’ll understand |
| --- | --- |
| [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) | How the hub takes an activation through its phases, and decides which runs next. |
| [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) | How advertised capabilities and evidence shape the work the hub proposes. |
| [Execution](https://github.com/leonapivato/ai-assistant/wiki/Execution) | How plans lead to permitted work or a zero-step reply, with an honest account of the outcome. |
| [Request lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle) | How one request travels from a conversation through the hub and back. |
| [Activations](https://github.com/leonapivato/ai-assistant/wiki/Activations) | What happens when pushed input wakes the assistant, and whose input carries authority. |
| [Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels) | The path between a spoke and the hub, for input and replies. |

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Sensors](https://github.com/leonapivato/ai-assistant/wiki/Sensors) | What brings the world into the hub. |
| [Actuators](https://github.com/leonapivato/ai-assistant/wiki/Actuators) | How the hub's decisions leave it. |

<details>
<summary>Sources and verification</summary>

The Planning and Execution links and division of responsibility were rechecked at [4e150836](https://github.com/leonapivato/ai-assistant/commit/4e150836f0a3b95352d36ce98bd41b123aecfef9), on 2026-09-10, against ADR-0211, ADR-0176 §6, and the orchestration loop and engine. The broader source review below retains its inspected revision.

Implementation inspected at [34b3f9e9](https://github.com/leonapivato/ai-assistant/commit/34b3f9e9cc9aec6af051e13fb0ce06bd1c3f2e63), on 2026-09-09.

The map groups responsibilities for explanation; it is not a package or deployment diagram. The lifecycle, scheduler, engine dependencies, and store wiring were inspected. This does not verify a running deployment or every operation's recovery behavior.

The calendar example is informed by the configured calendar input-file reader and its scheduled ingestion job. The inspected scheduler runs jobs serially with a delay after completion, informing the distinction between background work and exact-time execution.

- [Hub startup and shutdown](https://github.com/leonapivato/ai-assistant/blob/34b3f9e9cc9aec6af051e13fb0ce06bd1c3f2e63/src/ai_assistant/service/hub.py) and [scheduler and job table](https://github.com/leonapivato/ai-assistant/blob/34b3f9e9cc9aec6af051e13fb0ce06bd1c3f2e63/src/ai_assistant/service/scheduler.py).
- [Engine, today's fixed order of stages](https://github.com/leonapivato/ai-assistant/blob/34b3f9e9cc9aec6af051e13fb0ce06bd1c3f2e63/src/ai_assistant/orchestration/engine.py) and [component and store wiring](https://github.com/leonapivato/ai-assistant/blob/34b3f9e9cc9aec6af051e13fb0ce06bd1c3f2e63/src/ai_assistant/app/composition.py).
- [ADR-0083: resident hub](https://github.com/leonapivato/ai-assistant/blob/34b3f9e9cc9aec6af051e13fb0ce06bd1c3f2e63/docs/adr/0083-the-hub-is-a-resident-process.md), including its amendments, and [ADR-0218: conversation observation triggers](https://github.com/leonapivato/ai-assistant/blob/34b3f9e9cc9aec6af051e13fb0ce06bd1c3f2e63/docs/adr/0218-a-conversation-is-observed-once-it-goes-quiet-and-a-max-age-backstop-bounds-the-wait.md).
- [ADR-0084: client API](https://github.com/leonapivato/ai-assistant/blob/34b3f9e9cc9aec6af051e13fb0ce06bd1c3f2e63/docs/adr/0084-the-local-api-and-the-cli-as-a-client.md) and [ADR-0094: spoke boundaries](https://github.com/leonapivato/ai-assistant/blob/34b3f9e9cc9aec6af051e13fb0ce06bd1c3f2e63/docs/adr/0094-client-sensor-and-actuator-are-profiles-of-one-spoke.md).
- [Remote hub and data ownership](https://github.com/leonapivato/ai-assistant/blob/34b3f9e9cc9aec6af051e13fb0ce06bd1c3f2e63/docs/guide/remote-hub.md) and [ADR-0017: disclosure boundaries](https://github.com/leonapivato/ai-assistant/blob/34b3f9e9cc9aec6af051e13fb0ce06bd1c3f2e63/docs/adr/0017-egress-boundaries.md).

- The controller as a part of the hub: **Direction, not ratified** (owner, 2026-09-26). See [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller).

</details>
