[Home](https://github.com/leonapivato/ai-assistant/wiki) → **System overview**

**How do the hub and its spokes work together?**

The assistant has one **hub** at its center: a service that stays running, coordinates work, and owns the assistant's memory and durable state. A **spoke** connects to that hub from a separate process. Spokes bring the user and the outside world into contact with the assistant.

A spoke can serve three roles: **client**, **sensor**, and **actuator**. These are roles that can be combined, rather than three separate kinds of device.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJxFkMFqAjEQhl8lxOtKqdYWFhEWe7BQEPRYe8gms91gNmMnk1qrvnvjRjG3ZP7v-4ccpUYDspSNw71uFbF4X228SGf-sZFzZ8HztKaH2ZtnIKXZot_ITzEdDmenFXxHCByE8kYQhB36AOEkFgldxLrn5ohkrFcXsM910CEdkiPXrFN2DT4g9fFlHYB-1K0mtzhQAYzA--xSkvlFn6kit0j2L6X2SNuTqJK20hwVX8XVbfWMVT22jKyxg2zLg8AHB8naWOfKgalBNVAEJtxCORhNnsdQX6_DvTXcluPdb6HRIZWDx5fRZPIkC9kBdcoaWR4lt9BdPthAo6JjeS6kiozrg9eyZIpQyLgziuHVqi9SXX48_wOeA4tB)

```mermaid
flowchart LR
    C["Client<br/>Interaction"] <-->|Requests and responses| H["Hub<br/>Coordination and memory"]
    S["Sensor<br/>Observation"] -->|Released observations| H
    H -->|Authorized work| A["Actuator<br/>Action"]
    A -->|Outcomes| H

    style H fill:#dbeafe,stroke:#2563eb,stroke-width:3px,color:#172554
```

Arrows show information and work passing through the hub. Every spoke initiates its connection to the hub; an arrow pointing toward a spoke does not mean the hub opens a connection to it.

The map shows roles, not a count of devices.

## Responsibilities

| Part | Responsibility |
| --- | --- |
| **Hub** | Decides how to handle requests and observations, applies permissions, and maintains shared assistant state. |
| **Client** | Carries the user's requests, answers, and approval interactions. |
| **Sensor** | Supplies observations that the spoke has allowed to leave its device. The hub determines how to interpret and retain them. |
| **Actuator** | Carries out authorized work in its environment and reports the outcome. |

One device can combine roles: an interface that carries a user's request and also supplies observations would act as both client and sensor. The hub remains responsible for the assistant's decisions and authoritative state. Spokes may keep temporary interface or capture state.

Spokes can run on the hub's machine or on another admitted device. Connecting from another machine requires the supported authenticated connection.

## Example

You start a conversation on the web about getting the house ready for the evening. Later, you continue it from your phone. The assistant still has the conversation and your preferences because they belong to the hub; changing devices changes where you interact with it.

You ask for a reminder on your home device when it is time to wind down. The hub keeps the reminder, and the home device presents the notification when it is due. Your browser can be closed by then.

You also give the assistant permission to dim the living-room lights and adjust the thermostat within limits you choose. A connected home spoke reports the room temperature as a **sensor** and carries out the permitted changes as an **actuator**. The hub coordinates the work and keeps the outcome available when you next check from your phone.

The web, phone, and home device are different ways to reach the same assistant. Conversations, preferences, and permission decisions stay together as devices are added or changed.

## Explore deeper

| Page | What you’ll understand |
| --- | --- |
| [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) | What the central assistant owns and coordinates. |
| [Spokes](https://github.com/leonapivato/ai-assistant/wiki/Spokes) | How people and devices interact with the assistant. |
| [Request lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle) | How these parts cooperate to handle a request. |

<details>
<summary>Sources and verification</summary>

Implementation inspected at [c1ba38e7](https://github.com/leonapivato/ai-assistant/commit/c1ba38e7c7a5fdae99be65a701fa2780d08197fd), on 2026-09-09.

The role vocabulary and connection direction come from ADR-0094. The client interfaces and component wiring inform the explanation of shared state. The example illustrates the owner's intended experience of continuity and home-device coordination, consistent with the broader [project vision](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/VISION.md). It does not settle device protocols or create a milestone commitment.

- [ADR-0094: spoke roles and boundaries](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/docs/adr/0094-client-sensor-and-actuator-are-profiles-of-one-spoke.md), especially §§1–3, 6, 9–10.
- [ADR-0083: resident hub](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/docs/adr/0083-the-hub-is-a-resident-process.md) and [ADR-0084: client API](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/docs/adr/0084-the-local-api-and-the-cli-as-a-client.md), including their amendment records.
- [Hub implementation](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/src/ai_assistant/service/hub.py) and [component wiring](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/src/ai_assistant/app/composition.py).
- [Browser gateway](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/src/ai_assistant/interfaces/gateway/server.py) and [command-line client](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/src/ai_assistant/interfaces/cli.py).
- [Remote hub arrangement](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/docs/guide/remote-hub.md) and [ADR-0124: remote connection and device admission](https://github.com/leonapivato/ai-assistant/blob/c1ba38e7c7a5fdae99be65a701fa2780d08197fd/docs/adr/0124-the-hop-is-a-third-egress-boundary-and-a-device-is-admitted-by-two-facts.md).

</details>
