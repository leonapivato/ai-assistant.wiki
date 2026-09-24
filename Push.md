[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Sensors](https://github.com/leonapivato/ai-assistant/wiki/Sensors) → [External sensors](https://github.com/leonapivato/ai-assistant/wiki/External-sensors) → **Push**

**What does a push carry, and what comes back?**

A **push** is input a spoke sends the hub without being asked. It is the one way external sensors reach the hub today.

## What a push carries

| Part | What it is |
| --- | --- |
| **Input** | Text, or speech as a recording. |
| **Channel** | Which [channel](https://github.com/leonapivato/ai-assistant/wiki/Channels) it arrives on: a conversation or an informational event. |
| **Context** | Optional: recent history, or the message it replies to. |
| **Reply it accepts** | Whole text, streamed text, speech, or none. An informational event accepts none. |

## Context is quoted, never authority

The hub reads context as quoted material to help it understand the input. Context never counts as your instruction, even when it claims to come from you, and it is not stored as memory or conversation history.

## Speech

A spoken push arrives as a recording. The hub turns it into text and then discards the recording.

## When the hub is unreachable

The push fails with an error saying the hub is unavailable. The spoke keeps no copy to send again.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Channels](https://github.com/leonapivato/ai-assistant/wiki/Channels) | What the channel a push names decides. |
| [Activations](https://github.com/leonapivato/ai-assistant/wiki/Activations) | What happens once a push arrives. |

<details>
<summary>Sources and verification</summary>

Checked against [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0) on 2026-09-23.

- Input, channel and context: `ChannelInput`, `ChannelPayload` (text or speech) and `ChannelContext` (history, reply-to) in [`core/types.py`](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/core/types.py); [ADR-0274](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0274-channel-input-and-reply-contract.md).
- Reply: `WholeTextReply`, `StreamingTextReply` and `SpokenReply` (each "on the originating request"), sent with the input through the wire client's `receive` and `receive_streaming` ([`wire/client.py`](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/src/ai_assistant/wire/client.py)). An informational event must carry no reply capability.
- Context: ADR-0274 §5 as amended by [ADR-0276](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0276-an-activation-is-understood-before-it-is-associated-and-the-understanding-is-retained-with-its-episode.md): the understanding stage renders supplied context as quoted data; it reaches no memory, conversation history or authority record, and a claimed speaker or replied-to item establishes no owner instruction.
- Speech: transcribed by the hub's transcriber in `src/ai_assistant/models/`; `RecordedChannelTrigger` holds the envelope "after transient audio has been discarded".
- Unreachable hub: the wire client raises `HubUnavailableError` when nothing is listening; the [remote hub guide](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/guide/remote-hub.md) records that "a client holds nothing".

</details>
