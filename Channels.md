[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → **Channels**

**What is a channel?**

A **channel** is the path between an external sensor and the hub, owned by neither. The [spoke](https://github.com/leonapivato/ai-assistant/wiki/External-sensors#connect) opens the connection it rides on and names the channel with each input; the hub resolves it. It is a name on the input, not a separate hop: a spoke connects to the hub directly.

## What a channel decides

| It decides | How |
| --- | --- |
| **How the input is handled** | The channel type picks the policy. There are two today: a **conversation**, which carries replies, and an **informational event**, which is input only. |
| **What belongs together** | Inputs on the same channel share its identity: typed and spoken input in one conversation are one channel, whichever spoke sent them. |
| **Whether a reply can go back** | A conversation's reply returns on the request its input arrived on; an event gets none. |

A channel's identity carries no authority, audience, modality or memory ownership.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Activations](https://github.com/leonapivato/ai-assistant/wiki/Activations) | What happens once pushed input arrives. |
| [External sensors](https://github.com/leonapivato/ai-assistant/wiki/External-sensors) | What pushes on a channel. |

<details>
<summary>Sources and verification</summary>

Checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-23.

- [ADR-0274](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0274-channel-input-and-reply-contract.md) §2: identity is a type and an instance; `conversation` (instance = the store-minted conversation ID; typed and spoken inputs share it) and `informational_event` (instance supplied by the adapter) are the two supported types; identity conveys no authority, output audience, modality or memory ownership. §7: informational processing returns one transient summary and no reply.
- The hub accepts informational events over the local API; no shipped spoke sends one.

</details>
