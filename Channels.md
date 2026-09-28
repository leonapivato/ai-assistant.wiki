[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → **Channels**

## What is a channel?

A **channel** is a medium through which the hub meets the world: it carries input in and output out. All input the hub receives arrives on a channel, and all output it produces leaves on one. The channel is held by the hub, and the devices that reach it are only its presence out in the world. Each channel is a medium of its own, as separate from every other channel as a human's eyes are from their ears: it keeps its own brief memory of what it just carried and nothing flows between channels by itself. Channels of the same kind are separate media that follow the same rules.

```mermaid
flowchart LR
    W["The world<br/>people, places, services"] <--> SP["Spokes<br/>keyboards, screens, services"]
    subgraph H["Hub"]
        CH["Channel<br/>its kind, its window,<br/>what it declares"]
        CO["Controller"]
    end
    SP <-->|"attach to"| CH
    CH -->|"carries input"| CO
    CO -->|"output, as an action"| CH
    click CO "https://github.com/leonapivato/ai-assistant/wiki/Controller"
    classDef unbuilt stroke-dasharray: 5 5
    class CO unbuilt
```

## What a channel holds

| Part | What it is |
| --- | --- |
| **Its kind** | The medium it is, such as a text chat, an inbox, a timer or a service the assistant calls. Channels of one kind share their rules. |
| **Its identity** | Which channel this is. The hub states it; nothing carried on the channel can claim it. |
| **Its window** | The last few things it carried, kept exactly as they arrived: the channel's brief, raw memory, much as a human's echoic memory holds what was just heard before any thought about it. Only activating channels keep one. See [Channel window](https://github.com/leonapivato/ai-assistant/wiki/Channel-window). |
| **What it declares** | How its input is sensed and its output produced; who may perceive what goes out on it; what a finished [activation](https://github.com/leonapivato/ai-assistant/wiki/Activations) owes it, such as a reply; and whether it can carry output at all. |

## Two kinds of channel

Every channel declares whether its input starts an [activation](https://github.com/leonapivato/ai-assistant/wiki/Activations).

| | Activating channels | Service channels |
| --- | --- | --- |
| **What input on them does** | Starts an activation, whatever it is, including the user's answer to a question | Returns to the call that asked for it; it never wakes the assistant |
| **Their window** | Kept, as the channel's brief memory | None; what comes back joins the activation's episode |
| **What an activation may owe them** | A reply, a question or a notice | Nothing |
| **Where their output starts** | Replying, asking or notifying | A read or an act that [planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) chose and [acting](https://github.com/leonapivato/ai-assistant/wiki/Acting) runs |
| **Authority** | The user's own input can carry it | Never; everything on them is outside content |

Living things draw the same line between passive and active sensing. A bat's echolocation is a service channel: the bat sends out a call and the echo comes back on the same channel, into the hunt already under way, and never interrupts it. A sudden sound or a touch is an activating channel: nothing asked for it, and it claims attention on its own. One organ can carry both, as a human's peripheral vision catches sudden movement and turns the head while the centre of vision is pointed deliberately to inspect; one device can likewise carry both kinds of channel.

**A service channel only answers the assistant's own calls.** A read is output followed by input on the same channel: the query goes out and the results come back to the activation that is waiting. A service that answers later does so on an activating channel, such as a booking confirmed by email, and that answer starts an activation of its own that can join the [story](https://github.com/leonapivato/ai-assistant/wiki/Stories).

## Rules

- **The channel carries the input; the input never names its channel.** Which channel an input is on follows from what carried it, so where something came from is stated by the hub, never by its content.
- **All output leaves on a channel.** Replying, asking, notifying, searching and booking are all output on some channel, and what that channel declares about who perceives it applies to every one.
- **A channel's identity grants nothing.** It says where input came from, not what the input may authorize. Only the user's own input carries [authority](https://github.com/leonapivato/ai-assistant/wiki/Controller#authority).
- **Channels do not share memory.** Each window holds only what its own channel carried. What connects channels is the rest of the assistant's memory: the [episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window), [recall](https://github.com/leonapivato/ai-assistant/wiki/Recall) and [stories](https://github.com/leonapivato/ai-assistant/wiki/Stories).
- **A channel outlives its devices.** Several devices can reach one channel, one device can reach several channels, and a channel with no device attached still exists; nothing can reach it until one returns.
- **Inside the hub, everything is text.** Turning speech, images or other signals into input, and output into them, belongs to the channel's medium.

## Example

A text chat about a camping trip is open on a phone and a laptop: one channel, reached from two devices, with one window. An email from the campground arrives on the inbox, a different channel with its own window, and starts its own activation. The assistant connects the two through the trip's [story](https://github.com/leonapivato/ai-assistant/wiki/Stories), not through either channel. When it checks the forecast, the request goes out on the forecast service's channel and the answer comes back into the same activation.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Activations](https://github.com/leonapivato/ai-assistant/wiki/Activations) | What input on an activating channel starts. |
| [Channel window](https://github.com/leonapivato/ai-assistant/wiki/Channel-window) | The channel's brief memory, as understanding reads it. |
| [External sensors](https://github.com/leonapivato/ai-assistant/wiki/External-sensors) | The devices that reach the hub from outside. |
| [Actuators](https://github.com/leonapivato/ai-assistant/wiki/Actuators) | How the hub's decisions leave it. |

<details>
<summary>Sources and verification</summary>

Checked against [851200b5](https://github.com/leonapivato/ai-assistant/commit/851200b5) on 2026-09-28.

- A channel as a medium that carries all input and output, held by the hub, each instance as separate as a sense, kinds sharing rules, the window as its echoic memory, the input never naming its channel, text inside the hub: **Direction, not ratified** (owner, 2026-09-28). The redesign is tracked on [#2578](https://github.com/leonapivato/ai-assistant/issues/2578); for now only text channels are supported, and voice returns when a channel's medium can sense and produce speech.
- What is built ([ADR-0274](https://github.com/leonapivato/ai-assistant/blob/851200b5/docs/adr/0274-channel-input-and-reply-contract.md)):
  - A channel identity is a type and an instance, and conveys no authority, audience, modality or memory ownership (§2): **Built**.
  - Two types, `conversation` and `informational_event`, each dispatching a fixed processing policy (§2, §4); an informational event returns one summary and no reply (§7). The direction replaces per-type pipelines with the controller, and events become activations like any other.
  - The input names its target channel, which the hub validates (§3, `ChannelInput.target`); the direction has the hub resolve the channel from what carried the input.
  - A reply returns on the request its input arrived on, in the form the caller declared (`ReplyCapability`, §3–§4); the direction makes output an action on a channel.
  - Typed and spoken input in one conversation share one channel (§2); under the direction they are different media, and so different channels.
- Reads and acts as output on a service's channel: **Direction, not ratified** (owner, 2026-09-28). Today they are tool calls through the permission path and ADR-0154's single egress seam, which every outbound call already passes.
- Two kinds of channel, activating and service, declared per channel, with only activating channels keeping a window: **Direction, not ratified** (owner, 2026-09-28). What happens to a service's answer that arrives after its call has ended, such as a result after a timeout, is open with the durability questions on [#2584](https://github.com/leonapivato/ai-assistant/issues/2584).
- What each kind of channel declares in detail: left to the channel design on #2578.

</details>
