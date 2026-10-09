[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → **Channels**

## What is a channel?

A **channel** is a medium through which the hub meets the world: it carries input in and output out. Everything that crosses the hub's edge crosses on a channel: all new input arrives on one, and all output that leaves goes out on one. The channel is held by the hub, and the devices that reach it are only its presence out in the world. Each channel is a medium of its own, as separate from every other channel as a human's eyes are from their ears: it keeps its own brief memory of what it just carried and nothing flows between channels by itself. Channels of the same kind are separate media that follow the same rules.

```mermaid
flowchart LR
    U["People and places"] <--> SP["Spokes<br/>keyboards, screens, microphones"]
    SV["Services<br/>search, forecasts, bookings"]
    subgraph H["Hub"]
        CH["Channel<br/>its kind, its window,<br/>what it declares"]
        CO["Controller"]
    end
    SP <-->|"attach to"| CH
    SV <-->|"called through"| CH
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
| **Its window** | The last few things it carried, kept exactly as they arrived: the channel's brief, raw memory, much as a human's echoic memory holds what was just heard before any thought about it. Every channel keeps one. See [Place window](https://github.com/leonapivato/ai-assistant/wiki/Place-window). |
| **What it declares** | How its input is sensed and its output produced, and whether it can carry output at all; a **description** of what it is and what it expects, such as a reply, which [planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) is given and decides from; and its **requirements**, such as who may perceive what goes out on it, which the hub enforces by rule. |

## Activating and service channels

Every kind of channel declares whether its input starts an [activation](https://github.com/leonapivato/ai-assistant/wiki/Activations): a text chat, an inbox or a timer is **activating**; a search, a forecast or a booking service is a **service** channel.

| | Activating channels | Service channels |
| --- | --- | --- |
| **What input on them does** | Starts an activation, whatever it is, including the user's answer to a question | Returns to the call that asked for it; it never wakes the assistant |
| **Their window** | What arrived lately, which understanding reads | The recent calls, what was asked, when and how each ended, and what came back; the results are outside content and reach a model only through digesting |
| **What they expect** | Usually a reply, a question or a notice | Nothing |
| **Where their output starts** | Replying, asking or notifying | A read or an act that [planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) chose and [acting](https://github.com/leonapivato/ai-assistant/wiki/Acting) runs |
| **Authority** | The user's own input can carry it | Never; everything on them is outside content |

One device can carry channels of both sorts.

**A service channel only answers the assistant's own calls.** A read is output followed by input on the same channel: the query goes out and the results come back to the activation that is waiting. A service that answers later does so on an activating channel, such as a booking confirmed by email, and that answer starts an activation of its own that can join the [story](https://github.com/leonapivato/ai-assistant/wiki/Stories).

## What crosses a channel

**A channel is needed only where something crosses the hub's edge.** New input coming in and output going out each cross on a channel, so the hub states where input came from, and what the channel declares applies to everything that leaves. What stays inside the hub crosses nothing and needs no channel.

| | Crosses the hub's edge, on a channel | Stays inside the hub, directly |
| --- | --- | --- |
| **In** | New input, brought by a [sensor](https://github.com/leonapivato/ai-assistant/wiki/Sensors): a message from the user, an email arriving, a timer coming due, a search's results | The hub reading what it already holds: recalling a memory, the current time |
| **Out** | Output that leaves, carried by an [actuator](https://github.com/leonapivato/ai-assistant/wiki/Actuators): a reply, a question, an email sent, a search sent | The hub changing its own records: writing a memory, linking a story, setting a timer, starting or deleting a chat |

An action that stays inside the hub is still an action: [planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) chooses it, [authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) checks it and [acting](https://github.com/leonapivato/ai-assistant/wiki/Acting) runs and records it. Only the channel and the actuator are missing, because nothing leaves.

**A model call is processing, not output.** The hub calling a language model is how it thinks, not something it says or does, so it crosses no channel; what it may send is governed by the rules for [model calls](https://github.com/leonapivato/ai-assistant/wiki/Model-calls).

**Commands to the hub are not input.** A command that operates the hub itself, such as stopping an activation that is running or starting a new chat, comes straight from a device and is carried out by rule, without a model; it crosses no channel and nothing the assistant reads. A command's authority is the user's explicit act on an admitted device, not words a model reads, so a message never becomes a command. The same operations asked for in words are input like any other, and go through authorizing.

## Rules

- **The channel carries the input; the input never names its channel.** Which channel an input is on follows from what carried it, so where something came from is stated by the hub, never by its content.
- **All output that leaves goes out on a channel.** Replying, asking, notifying, searching and booking are all output on some channel, and what that channel declares about who perceives it applies to every one.
- **Expectations guide; requirements are enforced.** Planning is given what a channel expects and decides what to do, so the user can ask for no reply to one message. A requirement holds whatever a model produces: a rule checks it, and a fixed default takes over when it is not met.
- **A channel's identity grants nothing.** It says where input came from, not what the input may authorize. Only the user's own input carries [authority](https://github.com/leonapivato/ai-assistant/wiki/Authorizing#authority).
- **Channels do not share memory.** Each window holds only what its own channel carried. What connects channels is the rest of the assistant's memory: the [episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window), [recall](https://github.com/leonapivato/ai-assistant/wiki/Recall) and [stories](https://github.com/leonapivato/ai-assistant/wiki/Stories).
- **A channel outlives its devices.** Several devices can reach one channel, one device can reach several channels, and a channel with no device attached still exists; nothing can reach it until one returns.
- **Inside the hub, everything is text.** Turning speech, images or other signals into input, and output into them, belongs to the channel's medium.

## Example

A text chat about a camping trip is open on a phone and a laptop: one channel, reached from two devices, with one window. An email from the campground arrives on the inbox, a different channel with its own window, and starts its own activation. The assistant connects the two through the trip's [story](https://github.com/leonapivato/ai-assistant/wiki/Stories), not through either channel. When it checks the forecast, the request goes out on the forecast service's channel and the answer comes back into the same activation.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Activations](https://github.com/leonapivato/ai-assistant/wiki/Activations) | What input on an activating channel starts. |
| [Place window](https://github.com/leonapivato/ai-assistant/wiki/Place-window) | The recent context of the place an input arrived in, as understanding reads it. |
| [External sensors](https://github.com/leonapivato/ai-assistant/wiki/External-sensors) | The devices that reach the hub from outside. |
| [Actuators](https://github.com/leonapivato/ai-assistant/wiki/Actuators) | How the hub's decisions leave it. |

<details>
<summary>Sources and verification</summary>

Checked against [851200b5](https://github.com/leonapivato/ai-assistant/commit/851200b5) on 2026-09-28.

- A channel as a medium that carries all input and output, held by the hub, each instance as separate as a sense, kinds sharing rules, the window as its echoic memory, the input never naming its channel, text inside the hub: **Direction, not ratified** (owner, 2026-09-28). The redesign is tracked on [#2578](https://github.com/leonapivato/ai-assistant/issues/2578); the new channel design starts with text only, and voice joins it when a channel's medium can sense and produce speech. Meanwhile the existing spoken path is kept, fenced off at the channel's edge ([ADR-0280](https://github.com/leonapivato/ai-assistant/pull/2577) §2, proposed).
- What is built ([ADR-0274](https://github.com/leonapivato/ai-assistant/blob/851200b5/docs/adr/0274-channel-input-and-reply-contract.md)):
  - A channel identity is a type and an instance, and conveys no authority, audience, modality or memory ownership (§2): **Built**.
  - Two types, `conversation` and `informational_event`, each dispatching a fixed processing policy (§2, §4); an informational event returns one summary and no reply (§7). The direction replaces per-type pipelines with the controller, and events become activations like any other.
  - The input names its target channel, which the hub validates (§3, `ChannelInput.target`); the direction has the hub resolve the channel from what carried the input.
  - A reply returns on the request its input arrived on, in the form the caller declared (`ReplyCapability`, §3–§4); the direction makes output an action on a channel.
  - Typed and spoken input in one conversation share one channel (§2); under the direction they are different media, and so different channels.
- Reads and acts as output on a service's channel: **Direction, not ratified** (owner, 2026-09-28). Today they are tool calls through the permission path and ADR-0154's single egress seam, which every outbound call already passes.
- Two kinds of channel, activating and service, declared per channel: **Direction, not ratified** (owner, 2026-09-28). What happens to a service's answer that arrives after its call has ended, such as a result after a timeout, is open with the durability questions on [#2584](https://github.com/leonapivato/ai-assistant/issues/2584).
- A channel's description, what it is and what it expects, given to planning, which decides; requirements enforced by rule when a model falls short; the user waiving an expected reply for one message: **Direction, not ratified** (owner, 2026-09-28). Today every conversation input is answered on the request it arrived on ([ADR-0274](https://github.com/leonapivato/ai-assistant/blob/851200b5/docs/adr/0274-channel-input-and-reply-contract.md) §3–§4).
- What each kind of channel declares in detail: left to the channel design on #2578.
- Channels marking crossings: new input and output that leaves cross on a channel, while the hub reading or changing its own records is direct, with no channel and no actuator, and is still an action that is chosen, authorized and recorded; commands that operate the hub come straight from a device, are carried out by rule and take their authority from the user's explicit act, not from words: **Direction, not ratified** (owner, 2026-10-04). Checked against [71a4ac3c](https://github.com/leonapivato/ai-assistant/commit/71a4ac3c) on 2026-10-04: the hub holds no channel object; the hub's operations, such as abandoning a goal or cancelling a read, are reached as engine calls from the command line and the browser gateway, outside any channel; readers bring new content into the hub without a channel ([ADR-0093](https://github.com/leonapivato/ai-assistant/blob/71a4ac3c/docs/adr/0093-a-sensor-reads-a-source-and-proposes-what-it-read.md) §1), which this direction would change. No command to stop a running activation exists.
- A model call as processing rather than output, crossing no channel: **Direction, not ratified** (owner, 2026-10-04). What leaves through a model provider is governed by ADR-0174 §1's `models/` boundary.

</details>
