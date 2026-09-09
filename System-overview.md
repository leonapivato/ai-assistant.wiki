# System overview

**What are the major parts of the assistant, and what does each own?**

The system centers on a **hub**: a service that stays running, coordinates requests, and owns persistent assistant state. Browsers and the command-line interface are clients of that hub. Models, information sources, and tools supply capabilities that the hub coordinates.

Optional sources and integrations depend on configuration.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJx1UklPQjEQ_itNT5pAvBPCQUGMSEKAxAN4GNrhvWoX0kUkxv_utBWUqL29ed82yzsXTiLv8a12e9GCj2w5XFtG73q15tfe7QP6NX9i_W53wMZUG0PEPRyoVnHj-mtUv24IceOMASu7Wlnsb_zVQGiFNp5UCFrBIW0aD7uW3RHrLm1OmvmNqDayzVFjpsFaZRtGykw456WyEJWzZ6R7Ii1EizJplOzZbUJ2_ZGvKNcYkxLVRnyLHWbQOH8oTtlAI_jsdp6o8ubZwyUvkHkEiT78hZoSakqz1Qwk7OI_qCWhZuiNCoFaYZRcvIRTiuicZviGIv1qdFL5w9VFEQgqRBoxC9F5JKfL31bD78ryrIJWHhdyW0eyVU3yKEsO7QRoFkq_p2HOK3xadWbEegDbJGiwa3LPhbnz7lXJcj0V_mX7WE0sikg7ovN6VSRdKAsau2jLikHknrMj73BDIwIlee-dxxZNPliJW0g68o8OhxTd4mAF70WfsMPTTtKNDhXQcZla_PgETKXjEQ)

```mermaid
flowchart TD
    B["Browser"] <--> G["Gateway"]
    G <--> E
    C["Command-line<br/>client"] <--> E

    subgraph H["Hub"]
        E["Engine<br/>Planning and coordination"]
        J["Scheduled jobs"] --> E
        E <--> K["Context, memory<br/>and learning"]
        E <--> R["Source readers"]
        E <--> M["Model adapters"]
        E <--> T["Permission checks<br/>and tool execution"]
        K <--> D[("Persistent stores")]
        E <--> D
        T <--> D
    end

    F["Configured<br/>local sources"] --> R
    M <--> P["Language-model<br/>provider"]
    T <--> W["Connected services<br/>Search and actions"]
```

Arrows show requests, results, and information flow. The hub's boxes group responsibilities; they are not separate services or a complete inventory of internal calls. Local embedding and speech workers are omitted at this level.

## Responsibilities

| Part | Responsibility |
| --- | --- |
| **Browser and command-line client** | Accept input and display answers, progress, and approval requests. Assistant work is requested from the hub. |
| **Gateway** | Serves the browser interface, manages browser sessions, and relays communication to the hub. |
| **Engine** | Coordinates request routing, context gathering, planning, execution, response composition, and capture. Planning is one stage within this coordination. |
| **Context, memory and learning** | Assemble relevant information, retrieve stored knowledge, and process new observations or corrections through memory-writing rules. |
| **Source readers** | Obtain information from configured sources. The local sources shown include a permitted file root and calendar/email input files; they do not imply live mailbox or calendar-service connections. |
| **Model adapters** | Provide the interface through which planning, answering, and learning use the configured language-model provider. |
| **Permission checks and tool execution** | Evaluate requested operations, handle applicable approval requirements, invoke capabilities, and record decisions and outcomes. Web search gathers information through this external-service path. |
| **Persistent stores** | Hold memory, conversations, plans, grants, audit records, and other durable state on the hub's machine. |
| **Scheduled jobs** | Start configured background operations, such as source ingestion, observation, and maintenance, through the engine. |

## Boundaries that matter

**Interaction and state have different homes.** The gateway keeps browser session state; the hub owns durable assistant records. One resident hub runs per data directory. Clients can share that hub without each building a separate assistant or opening its stores.

**The hub and clients can run on different machines.** A local installation can keep them together. Remote clients use the supported authenticated connection over an enrolled private network. Moving a client does not move the assistant's stores.

**A model call supplies a result to the coordinating code.** Planning suggestions and generated text pass back through the hub's workflow. Permission checks, tool execution, and durable recording remain explicit parts of that workflow. Model calls and external tool calls have their own disclosure rules; their arrows do not imply unrestricted data access.

**Subsystems meet through contracts.** In the code, shared interfaces and types live in `core/`. The `app/` composition root constructs concrete components and connects them. This lets orchestration work with defined capabilities while provider and storage details remain in their respective subsystems.

## Example: summarizing a project note

Suppose a user asks in the browser: “Summarize the project note.” The gateway passes the request to the hub. If the note is available through the configured file source and the planner requests it, the reader supplies its content for the answer. The hub coordinates the model call and returns the response through the gateway. Conversation records remain on the hub even if the browser closes.

This example follows the component boundaries. The decisions about whether to read, ask for clarification, or stop belong inside the request and planner flows.

<details>
<summary>Sources and verification</summary>

Implementation inspected at [c1ba38e7](https://github.com/leonapivato/ai-assistant/commit/c1ba38e7c7a5fdae99be65a701fa2780d08197fd), on 2026-09-09.

This is a description of the inspected implementation, not a check of a running deployment.

Implementation links are fixed to the inspected revision:

- [Hub lifecycle and scheduler](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/src/ai_assistant/service/hub.py), and [component wiring](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/src/ai_assistant/app/composition.py).
- [Client and hub roles](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/docs/guide/README.md), and [remote hub arrangement](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/docs/guide/remote-hub.md).
- [Composition root and subsystem contracts](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/src/ai_assistant/app/__init__.py).

Architectural decisions, including their amendment records:

- [ADR-0083: resident hub](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/docs/adr/0083-the-hub-is-a-resident-process.md) and [ADR-0084: client API](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/docs/adr/0084-the-local-api-and-the-cli-as-a-client.md).
- [ADR-0042: adapters and composition](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/docs/adr/0042-the-interface-adapter-contract.md).
- [ADR-0017: disclosure boundaries](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/docs/adr/0017-egress-boundaries.md) and [ADR-0154: external tool boundary](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/docs/adr/0154-the-tools-egress-seam-is-designated-and-the-fourteen-conditions-are-attested-in-code.md).

</details>

[Back to Home](https://github.com/leonapivato/ai-assistant/wiki)
