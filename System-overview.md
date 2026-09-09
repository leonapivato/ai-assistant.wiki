**How do the hub and its spokes work together?**

The assistant has one **hub** at its center: a service that stays running, coordinates work, and owns the assistant's memory and durable state. A **spoke** connects to that hub from a separate process. Spokes bring the user and the outside world into contact with the assistant.

A spoke can serve three roles: **client**, **sensor**, and **actuator**. These are roles that can be combined, rather than three separate kinds of device.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJxFkMFOAjEQhl-lKdddjSCaNIRksx4wMSGBo3jobmfdhm4Hp1MRgXd32ULsrZ3_-_5Jj7JGA1LJxuG-bjWxeFttvOhP-b6RpbPgeVbR_fzVM5Cu2aLfyA8xy_P5aQVfEQIHob0RBGGHPkA4iUWPLmI1cCUiGev1BRxyHXRIh96RatZ9dg0-IA3xZRWAvvWtJr8bahzoAEbg__DSkgSLFCoit0j2t4_tkbYnUfTiouao-aoubssnrkjcMnKNHSRfmgQ-OOi9jXVOjUwFuoEsMOEW1Gg8fZpAdb3me2u4VZPdT1ajQ1Kjh-fxdPooM9kBddoaqY6SW-guf2yg0dGxPGdSR8b1wddSMUXIZNwZzfBi9SfpLj2e_wDeZYvL)

```mermaid
flowchart LR
    C["Client<br/>Interaction"] <-->|Requests and responses| H["Hub<br/>Coordination and memory"]
    S["Sensor<br/>Observation"] -.->|Released observations| H
    H -.->|Authorized work| A["Actuator<br/>Action"]
    A -.->|Outcomes| H

    style H fill:#dbeafe,stroke:#2563eb,stroke-width:3px,color:#172554
```

Arrows show information and work passing through the hub. Every spoke initiates its connection to the hub; an arrow pointing toward a spoke does not mean the hub opens a connection to it.

**Implementation scope:** solid lines show the implemented client interaction. Dotted lines show the sensor and actuator spoke roles defined by the architecture; dedicated spokes for those roles are not present in the inspected implementation. The map shows roles, not a count of devices.

## Responsibilities

| Part | Responsibility |
| --- | --- |
| **Hub** | Coordinates reasoning, planning, permissions, and learning; owns memory, conversations, and durable records. |
| **Client** | Carries the user's requests, answers, and approval interactions. |
| **Sensor** | Supplies observations that the spoke has allowed to leave its device. The hub determines how to interpret and retain them. |
| **Actuator** | Carries out authorized work in its environment and reports the outcome. |

One device can combine roles: an interface that carries a user's request and also supplies observations would act as both client and sensor. The hub remains responsible for the assistant's decisions and authoritative state. Spokes may keep temporary interface or capture state.

Spokes can run on the hub's machine or on another admitted device. Connecting from another machine requires the supported authenticated connection. Internal readers, model adapters, and stores are parts the hub uses; they are outside this map's focus on spoke interaction.

## Example

In the implemented browser and command-line setup, two client spokes reach the same hub:

```text
Browser ⇄ Gateway ⇄ Hub ⇄ Command-line client
```

The **gateway** is the browser's spoke: it serves the interface and relays requests to the hub. The **command-line client** connects to the hub directly. Both use the same assistant state.

Suppose the browser user asks, “Summarize the project note.” The gateway relays the request. If the note is available through a configured file source and the planner requests it, the hub reads it, coordinates the model call, and returns the answer through the gateway. Conversation records remain at the hub when the browser closes.

The file reader in this example runs inside the hub; it is not a sensor spoke. Likewise, the hub's existing tool integrations do not establish that an actuator spoke has been built.

<details>
<summary>Sources and verification</summary>

Implementation inspected at [c1ba38e7](https://github.com/leonapivato/ai-assistant/commit/c1ba38e7c7a5fdae99be65a701fa2780d08197fd), on 2026-09-09.

The role vocabulary comes from ADR-0094. The concrete example was checked against the hub, client interfaces, and component wiring at this revision. This is a code and architecture inspection, not a check of a running deployment. The sensor and actuator roles describe the accepted architecture, not implemented dedicated spokes.

- [ADR-0094: spoke roles and boundaries](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/docs/adr/0094-client-sensor-and-actuator-are-profiles-of-one-spoke.md), especially §§1–3, 6, 9–10.
- [ADR-0083: resident hub](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/docs/adr/0083-the-hub-is-a-resident-process.md) and [ADR-0084: client API](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/docs/adr/0084-the-local-api-and-the-cli-as-a-client.md), including their amendment records.
- [Hub implementation](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/src/ai_assistant/service/hub.py) and [component wiring](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/src/ai_assistant/app/composition.py).
- [Browser gateway](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/src/ai_assistant/interfaces/gateway/server.py) and [command-line client](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/src/ai_assistant/interfaces/cli.py).
- [Remote hub arrangement](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/docs/guide/remote-hub.md) and [ADR-0124: remote connection and device admission](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/docs/adr/0124-the-hop-is-a-third-egress-boundary-and-a-device-is-admitted-by-two-facts.md).

</details>

[Back to Home](https://github.com/leonapivato/ai-assistant/wiki)
