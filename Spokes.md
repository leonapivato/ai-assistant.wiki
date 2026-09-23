[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → **Spokes**

**What belongs at the edge of the assistant, and how does it connect to the hub?**

A spoke is the part that connects a person or an environment to the assistant. It runs separately from the hub and opens a connection to it. A single spoke can combine client, sensor, and actuator roles according to what it does.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJwljsFqAzEMRH9F6Lyh9yXk1EIKPZT6mO1BayuNaSwtsp0Qkvx7Xa9uM8wbzR29BsYRj2e9-hNZgY-vSaDd22HCT7asAmrAcommkljKhN-w3Wx24FrCLfrL29ledu9S2MiXqDKAzpntQqtYzYatxa7Tj06CLiwZvIpwTz1g31r3de6dri3iAJRzzIX6axwwsSWKAcc7lhOn__mBj1TPBZ8DUi3qbuJxLFZ5wLoEKvwa6ccorebzD4cOVRA)

```mermaid
flowchart LR
    E["Person or environment"] <--> S["Spoke<br/>Interaction, observation, action"]
    S <-->|Spoke opens connection| H["Hub<br/>Shared assistant"]
```

Arrows show information and results moving in both directions. The spoke opens the connection; the hub can respond over it. A spoke may run on the same machine as the hub or on an admitted remote device.

## Responsibilities

| Role | What the spoke does |
| --- | --- |
| **Client** | Carries a person's requests and presents responses, notifications, and approval choices. |
| **Sensor** | Supplies observations released from its environment, keeping their source distinguishable from the user's own instructions. |
| **Actuator** | Performs authorized work in its environment and reports what happened. |

These roles describe behavior, not a fixed device taxonomy. A home device might present a reminder, report a temperature, and adjust a light through one connection.

The spoke handles its local interaction and the information it releases. The hub owns the assistant's interpretation, shared knowledge, and permission decisions. Temporary interface state or capture buffers can live at the spoke without becoming the authoritative assistant history.

Implementations adapt this boundary to their setting. A command-line client connects a terminal to the hub. A browser gateway connects a web interface to the hub; the browser talks to the gateway, and the gateway acts as the spoke. A voice interface adds capture and playback interactions, while the location of speech processing belongs to the design of that implementation.

## Example

You begin a conversation in a browser and continue from your phone. Both interfaces reach the same hub, so the conversation follows you. Your home device can present a notification from that assistant without owning a separate copy of its memory.

If the home device also reports room temperature and carries out a permitted adjustment, it combines sensor and actuator roles. Its responsibilities grow, but ownership of the assistant's shared decisions stays with the hub.

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) | What remains centrally owned when a spoke changes or disconnects. |
| [Request lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle) | How a request and its outcome travel between these parts. |

<details>
<summary>Sources and verification</summary>

Design grounded in ADR-0094 and client boundaries inspected at [34b3f9e9](https://github.com/leonapivato/ai-assistant/commit/34b3f9e9cc9aec6af051e13fb0ce06bd1c3f2e63), on 2026-09-09. The home-device example illustrates the ADR-0094 roles; no such spoke is implemented at this revision, and the spokes that exist are the command-line client, the browser gateway and the voice interface.

- [ADR-0094: spoke roles, connection direction, and edge responsibilities](https://github.com/leonapivato/ai-assistant/blob/34b3f9e9cc9aec6af051e13fb0ce06bd1c3f2e63/docs/adr/0094-client-sensor-and-actuator-are-profiles-of-one-spoke.md), especially §§1–3, 5–9.
- [Gateway boundary](https://github.com/leonapivato/ai-assistant/blob/34b3f9e9cc9aec6af051e13fb0ce06bd1c3f2e63/src/ai_assistant/interfaces/gateway/server.py) and [command-line interface](https://github.com/leonapivato/ai-assistant/blob/34b3f9e9cc9aec6af051e13fb0ce06bd1c3f2e63/src/ai_assistant/interfaces/cli.py).
- [Client and remote-hub arrangement](https://github.com/leonapivato/ai-assistant/blob/34b3f9e9cc9aec6af051e13fb0ce06bd1c3f2e63/docs/guide/remote-hub.md).

</details>
