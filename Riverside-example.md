[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Activations](https://github.com/leonapivato/ai-assistant/wiki/Activations) → [Processing an activation](https://github.com/leonapivato/ai-assistant/wiki/Processing-an-activation) → **Riverside example**

## What is the Riverside example?

One situation used across the phase pages, so each phase can be followed on the same activations.

A user is planning a two-night camping trip to Riverside with their kids, in a conversation with the assistant. Later, on a separate channel, a notice arrives from the parks service saying that Riverside campground is closed until further notice because of flooding on the access road. The user then says "Riverside is closed", and afterwards asks the assistant to "compare Riverside and Lakeview for us, but don't book anything".

## Understanding

The notice's channel supplies no context, but the [episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window) holds the camping conversation. [Understanding](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) records the notice's meaning as a report that the campground is closed. It relates the notice to the planned trip and marks that link as **inferred**, since it rests only on the name. It leaves three things unresolved, namely whether it is the same Riverside, whether "until further notice" overlaps the trip dates, and the fact that the notice is a third-party report rather than something the user said. It does not cancel the trip, suggest another campsite, or ask the user anything.

The same three words, "Riverside is closed", typed into a new conversation with nothing recent to connect them to, are understood as a statement about something unknown, with its referent unresolved.

*Placeholder: the later phases will be added here once they are designed.*

<details>
<summary>Sources and verification</summary>

The scenario is the one the M37 exit demonstrations ran against a live hub, recorded on [#2544](https://github.com/leonapivato/ai-assistant/issues/2544) (comment of 2026-09-23).

- Understanding: **Built**. What understanding made of the notice, and of "Riverside is closed" in a new conversation, is from the understandings recorded in that run, with wording shortened.

</details>
