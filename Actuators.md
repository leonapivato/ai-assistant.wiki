[Home](https://github.com/leonapivato/ai-assistant/wiki) → **Actuators**

**How do the assistant's decisions leave the hub?**

An **actuator** carries a decision from the hub out into the world. Most actuators run inside the hub. A [spoke](https://github.com/leonapivato/ai-assistant/wiki/External-sensors#connect) is a separate program that connects to the hub from the edge; today every spoke carries a conversation, so writing the reply is the one action that happens at the edge.

## Actuators today

| Actuator | What it does |
| --- | --- |
| **A conversation** | Writes the reply, including questions and approval requests, to the command line, the browser, or voice. |
| **Email** | Sends a message from a connected account, when one is configured. |
| **Booking** | Quotes and makes a booking. Simulated: it reaches no real provider and moves no money. |

## Permission

**No action leaves without a ruling.** Before an actuator runs, the hub prepares the complete call and gets a policy ruling: allow, refuse, or ask you. Asking pauses the work until you answer in the conversation. Every decision is recorded. [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) follows the process.

## Example

You ask the assistant to email a friend the plan for Saturday. It drafts the message, and the hub rules on the send. Without a standing permission it asks you first; you approve in the conversation, the email goes, and the reply tells you it was sent.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Sensors](https://github.com/leonapivato/ai-assistant/wiki/Sensors) | The other half: how the world comes into the hub. |
| [Execution](https://github.com/leonapivato/ai-assistant/wiki/Execution) | How the hub carries out a plan's steps. |
| [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) | How a call is allowed, refused, or paused for your answer. |

<details>
<summary>Sources and verification</summary>

Checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-23.

- [Email sending](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/tools/send_email.py) and the [simulated booking provider](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/tools/booking.py) (ADR-0273 §7: it "reaches no system outside the deployment, moves no money").
- Permission: the ruling, recording and confirmation steps as described on the Permission and approval page.
- Spokes: [ADR-0094](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0094-client-sensor-and-actuator-are-profiles-of-one-spoke.md); see the Sensors page's sources for how this wiki reads the client profile. No standalone actuator spoke exists.

</details>
