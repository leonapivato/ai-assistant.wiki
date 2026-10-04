[Home](https://github.com/leonapivato/ai-assistant/wiki) → **Actuators**

## What is an actuator?

An **actuator** is anything that carries output from the hub out into the world. It takes what a [channel](https://github.com/leonapivato/ai-assistant/wiki/Channels) carries out and acts on it; an actuator never takes output from the rest of the hub directly, so what the channel declares about who perceives its output applies to everything an actuator does.

There are two kinds, by where they run:

- An **internal actuator** runs inside the hub and reaches a service over the network itself.
- An **external actuator**, the hub's voice and hands, runs outside the hub, on a spoke, and receives its output over a connection the spoke opened.

```mermaid
flowchart LR
    subgraph H["Hub"]
        CO["Controller<br/>acting"] --> CH(["Channel"])
        CH --> IA["Internal actuator"]
        CO -->|"actions inside the assistant,<br/>no channel"| R[("The hub's own records")]
    end
    IA --> SV["A service<br/>email, booking"]
    CH --> EA["External actuator<br/>on a spoke"]
    EA --> U["The user<br/>a screen, a speaker"]
    click CH "https://github.com/leonapivato/ai-assistant/wiki/Channels"
    click CO "https://github.com/leonapivato/ai-assistant/wiki/Acting"
    style H fill:#dbeafe,stroke:#2563eb,color:#172554
    style CH fill:#fdf2f8,stroke:#db2777,color:#831843
```

## What goes out

| Output | Its channel | Its actuator |
| --- | --- | --- |
| **A reply, a question or a notice to the user** | An activating channel that reaches the user, such as a text chat | External, on the spoke that shows or says it |
| **An act in the world**, such as sending an email or making a booking | A service channel | Internal, calling the service |
| **A read**, such as a search or a forecast | A service channel; the answer comes back on the same channel | Internal, sending the request |

## Rules

- **Nothing leaves before it is authorized.** Every output is an action that [planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) chose, [authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) allowed and [acting](https://github.com/leonapivato/ai-assistant/wiki/Acting) runs; an actuator carries out that decision and makes none of its own.
- **Only what leaves needs an actuator.** An action inside the assistant changes only the hub's own records, such as writing a memory, linking a story or setting a timer. It runs directly, with no channel and no actuator, and is still chosen, authorized and recorded like any other action ([what crosses a channel](https://github.com/leonapivato/ai-assistant/wiki/Channels#what-crosses-a-channel)).
- **Every outcome is recorded.** Each act is recorded as done, not done or unknown, and an unknown outcome is never treated as a failure.
- **An external actuator keeps nothing that matters.** It shows or says what it is given; the record of what went out stays in the hub.

## Example

The user asks the assistant to email a friend the plan for Saturday. Planning drafts the message, and authorizing checks the send. Without a standing permission, a question goes out on the user's chat and a spoke shows it. The user's yes starts a new activation; the email then goes out on the email service's channel, sent by an internal actuator, and the reply confirming it goes back out on the chat.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Sensors](https://github.com/leonapivato/ai-assistant/wiki/Sensors) | The other half: how the world comes into the hub. |
| [Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels) | The medium every output leaves by, and what it declares. |
| [Acting](https://github.com/leonapivato/ai-assistant/wiki/Acting) | The phase that runs authorized actions and records what happened. |

<details>
<summary>Sources and verification</summary>

Checked against [851200b5](https://github.com/leonapivato/ai-assistant/commit/851200b5) on 2026-09-28.

- What is built: [email sending](https://github.com/leonapivato/ai-assistant/blob/851200b5/src/ai_assistant/tools/send_email.py) from a connected account, and a [simulated booking provider](https://github.com/leonapivato/ai-assistant/blob/851200b5/src/ai_assistant/tools/booking.py) that "reaches no system outside the deployment, moves no money" (ADR-0273 §7). Replies are written to the command line, the browser or voice as the response to the request the input arrived on ([ADR-0274](https://github.com/leonapivato/ai-assistant/blob/851200b5/docs/adr/0274-channel-input-and-reply-contract.md) §3–§4). Every outbound call passes one egress seam (ADR-0154).
- Spokes carry both a sensor and an actuator profile: [ADR-0094](https://github.com/leonapivato/ai-assistant/blob/851200b5/docs/adr/0094-client-sensor-and-actuator-are-profiles-of-one-spoke.md). No standalone actuator spoke exists.
- Every output leaving on a channel, actuators taking output only from a channel, replies and questions as actions, reads and acts on service channels: **Direction, not ratified** (owner, 2026-09-28; [Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels)). Delivering a reply as an action departs from [ADR-0170](https://github.com/leonapivato/ai-assistant/blob/851200b5/docs/adr/0170-a-reply-is-not-a-tool-the-turn-composes-its-answer-and-the-outcome-carries-it.md)'s "a reply is not a tool"; open on [#2593](https://github.com/leonapivato/ai-assistant/issues/2593).
- Authorization, the done / not done / unknown record and the answer as a new activation: **Direction, not ratified**, on [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller). The built permission path is on [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval).
- An actuator only for output that leaves the hub, and actions inside the assistant running directly on its own records with no channel: **Direction, not ratified** (owner, 2026-10-04; [Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels#what-crosses-a-channel)), checked against [71a4ac3c](https://github.com/leonapivato/ai-assistant/commit/71a4ac3c) on 2026-10-04. It narrows the 2026-09-28 reading that every output, inside actions included, leaves on a channel. Every outbound call already passes ADR-0154's single egress seam, which matches actuators being the only way out.

</details>
