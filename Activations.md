[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → **Activations**

## What is an activation, and whose input can direct it?

An **activation** is one pushed input waking the assistant. When the hub finishes processing it, an **episode** records it: the input, where it came from, any response, and the outcome.

## What an activation is made of

```mermaid
flowchart LR
    CH["A channel"] -->|"carries a pushed input"| H["Hub"]
    H -->|"builds"| A
    click CH "https://github.com/leonapivato/ai-assistant/wiki/Channels"
    click H "https://github.com/leonapivato/ai-assistant/wiki/Hub"
    subgraph A["An activation"]
        P["What arrived"]
        C["The channel it came on"]
    end
    P -->|"typed, kept exactly"| T["Its words"]
    P -->|"speech, transcribed"| T
    P -.->|"image, described<br/>not yet implemented"| T
    C -->|"stated by the hub,<br/>never by the words"| R["Where it came from<br/>the user, or a report received"]
    C -->|"recent context"| W["What came before<br/>on that channel"]
    linkStyle 4 stroke-dasharray: 5 5
```

An activation needs a channel, because the channel is what says where an input came from, brings what came before it and decides how it is handled. A [channel](https://github.com/leonapivato/ai-assistant/wiki/Channels) carries a pushed input to the hub, and the hub builds the activation from it. An activation has two halves. **What arrived** becomes words, kept exactly when typed and transcribed when spoken. **The channel it came on** tells the hub where it came from and brings what came before on that channel. Where it came from is stated by the hub, never by the words: the channel, the place within it, such as one conversation, and the **author**, meaning who wrote it, how sure the hub is of that (established, claimed or unknown) and when it was written. So nothing in the words can claim to be the user. That is attribution, not authority, which is covered below.

## Push activates, pull does not

**Every pushed input is an activation; a pull never is.** Whether input starts an activation is decided for each input, not for each kind of channel. A **push** is input nobody asked for, such as a message, new mail or a reminder coming due. A **pull** is the assistant asking and the far side answering within that request, such as a forecast; its answer returns to the activation that asked, and an answer that arrives after that activation ended is a push of its own. A **doorbell** says only that something is waiting; it is a push, and the activation it starts pulls the content. A person's reply is never a pull's answer: it is a push. The assistant's own writing never starts an activation.

## Authority

**Only you carry authority.** Your own input directs the assistant and answers its approval questions. Input carries your authority only when its author is established as you and you sent it as an instruction; each kind of channel declares whether its input can. A message you write in a conversation can. A reminder you set cannot: you wrote it for later, not as an instruction to act on when it comes due. Whether a message that can carry authority actually instructs something, and what, is part of what [understanding](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) makes of it. A channel's identity carries none. Everything else the hub senses is outside content: it can inform a plan but not authorize one, so an action planned over it asks you first and a belief drawn from it waits for your confirmation. An event from outside is an activation like any other, still unable to authorize anything. [Outside-content lineage](https://github.com/leonapivato/ai-assistant/wiki/Outside-content-lineage) has the details and the one exception, web search.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) | How the hub takes an activation through its phases. |
| [Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels) | Where pushed input arrives. |
| [Outside-content lineage](https://github.com/leonapivato/ai-assistant/wiki/Outside-content-lineage) | How outside content is tracked, and where it makes an action ask. |

<details>
<summary>Sources and verification</summary>

Checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-23; the 2026-10-05 changes against [8fe54b36](https://github.com/leonapivato/ai-assistant/commit/8fe54b36).

- Activations and episodes: [ADR-0275](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0275-an-episode-records-one-activation-after-processing-ends.md) and [ADR-0276](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0276-an-activation-is-understood-before-it-is-associated-and-the-understanding-is-retained-with-its-episode.md). The engine reserves an activation for every accepted channel input, informational events included, and records its episode when processing ends.
- An activation needs a channel, and internal sensors have none yet: **Direction, not ratified** (owner, 2026-09-26). It replaces "internal sensors never start an activation" as the reason, leaving room for an internal channel such as a timer. In the code, one activation kind has no channel, the resume of parked work (`RecordedResumeTrigger`, understood as `no_input`), which a design of internal channels would either give a channel or name as the exception. Refined 2026-10-04 (owner): an internal sensor that brings new input, such as a timer coming due, has a channel; the hub reading its own records needs none ([Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels#what-crosses-a-channel)).
- Scheduled pulls (the calendar and email readers, jobs in [the scheduler](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/service/scheduler.py)) run outside any activation; pulls a plan asks for run inside one ([Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing)).
- Channel, place and author stated by the hub; push, pull and doorbell decided per input; a late answer and a person's reply as pushes; the assistant's own writing never starting an activation; authority only for input whose author is established as the user and that the user sent as an instruction; a reminder authorizing nothing: **Ratified**, [ADR-0292](https://github.com/leonapivato/ai-assistant/blob/8fe54b36/docs/adr/0292-a-channel-is-the-spokes-facing-one-thing-and-the-assistants-edge-is-its-own.md) §5, §6; **Built** for the conversation, whose messages are the user's, established, sent as an instruction ([ADR-0293](https://github.com/leonapivato/ai-assistant/blob/8fe54b36/docs/adr/0293-the-hubs-chat-is-a-hosted-medium-and-a-conversation-keeps-its-own-transcript.md) §4). Whether a message instructs, and what, being understanding's meaning: **Direction, not ratified** (owner, 2026-10-05). Events becoming activations like any other: **Direction, not ratified** (owner, 2026-09-27).
- Authority, as first built: [ADR-0274](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0274-channel-input-and-reply-contract.md) §2 (identity conveys no authority) and §7 (informational processing takes no action); outside-content lineage and belief confirmation as described on that page.

</details>
