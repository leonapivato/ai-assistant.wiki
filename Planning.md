[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → **Planning**

## What does planning decide?

**Planning** is the phase that decides what the assistant should do for an activation. It reads what the activation has become so far, what the activation's [stories](https://github.com/leonapivato/ai-assistant/wiki/Stories) already hold, what the assistant is able to do and what the activation's [channel](https://github.com/leonapivato/ai-assistant/wiki/Channels) expects back, and it proposes a **plan**: the reads and acts to carry out, the timers and watches to set, and what to write where. When there is nothing to do in the world, the plan is the reply itself, and once the plan's actions are done, planning's last round writes the report. Planning proposes and never permits; every action it names goes to [authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) first. It works in rounds, the way a human forms a plan, looks something up and plans again with what they found.

```mermaid
flowchart LR
    E["The episode<br/>understanding, recalled memories"] --> P["Planning"]
    M["Memory searched by planning"] --> P
    S["The activation's stories<br/>earlier plans, questions, approvals"] --> P
    D["Digested evidence"] --> P
    C["Advertised capability names"] --> P
    CH["What the channel expects back"] --> P
    P -->|"a plan"| A["Authorizing"]
    A --> X["Acting"]
    X -->|"results, evidence, effects"| P
    click A "https://github.com/leonapivato/ai-assistant/wiki/Authorizing"
    click X "https://github.com/leonapivato/ai-assistant/wiki/Acting"
    click S "https://github.com/leonapivato/ai-assistant/wiki/Stories"
    click C "https://github.com/leonapivato/ai-assistant/wiki/Advertised-capability-names"
    click CH "https://github.com/leonapivato/ai-assistant/wiki/Channels"
    classDef unbuilt stroke-dasharray: 5 5
    class S,D,CH,M unbuilt
```

## What a round holds

A planning round is the model's own response, in the shape models are trained to act in:

| Part | What it is |
| --- | --- |
| **Its text** | The message: a reply, a question or a notice, written into a place. Planning writes the words itself; nothing rewords them afterwards. Replying where the input came from is the usual case, not a rule. What the channel expects says whether a reply is wanted; the user can ask for no reply to one message, but a failure or an unknown outcome is always reported. It goes out as soon as the round is recorded, without waiting for the round's calls; where the place takes no message, as for an event, it is kept in the episode and written nowhere. |
| **Its tool calls** | What to do: a web search, a forecast, a booking, an email, a note on a story, a memory to keep. Calls in one response run in parallel. |
| **Episode notes** | Notes on this activation, kept with the round in its episode and read wherever the episode is read, whether or not it is in a [story](https://github.com/leonapivato/ai-assistant/wiki/Stories). Writing them is optional; most activations leave none. |

There are no kinds of step. What a call does, whether it changes the world, whether its result needs digesting, whether it may be repeated, is declared by the capability it calls ([Acting](https://github.com/leonapivato/ai-assistant/wiki/Acting#what-each-capability-declares)), and every rule reads that declaration. Calls that depend on each other go in different rounds: a call that needs another's result, or its success, waits for the next round, which sees it. No call ever refers to another's output.

A round's text never claims how its own calls went, since their outcomes come only after the round. When the user will want to hear how a call in the world went, planning marks another round, and that round reports it.

A **question** is an ordinary message. It shows what an answer would approve: the parts, the values that matter and any limits, and how a condition will be checked, such as "less than a 30% chance of rain". What it asks approval for is kept in the round, beside the message, and the user's answer is an ordinary message that [understanding](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) reads with the question in the window.

A round is never edited, and each is kept in the activation's episode.

## Rounds

Planning runs again whenever the episode gains something the plan did not have:

| When the episode gains | Planning |
| --- | --- |
| A new understanding version | Starts over |
| A result, after digesting where it carries outside text | Runs its next round |
| A call that failed or came back unknown | Runs its next round |
| The round's mark that another round is needed, once its calls finish | Runs its next round, which writes the report when nothing is left to do |

The next round waits until every call of the round has finished, digests included. Each digest starts as soon as its result arrives, so the wait is the slowest call and its digest, and a call's deadline bounds it.

Anything else ends the activation after the round: a note, a memory, a link, or an effect in the world that succeeded with nothing to follow brings no round. Planning marks a round as needing another when a later step depends on its calls, or to report how a call in the world went.

Each round is one step the [controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) runs, so the controller decides every further round and a stop lands between rounds. A limit on rounds, and an end when no progress is made (a round with no calls), keep it from running forever.

**The report** says what happened, from acting's record of each effect: done, not done or unknown. It never claims more than that record shows, so an effect whose outcome is unknown is reported as unknown.

## Rules

- **It proposes; it never permits.** A plan grants nothing. Whether each action may run is authorizing's decision, by rule.
- **It never reads raw outside content.** It sees outside content only through [understanding's](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) and [digesting's](https://github.com/leonapivato/ai-assistant/wiki/Digesting) records, which keep the mark of where the content came from. That holds for memory too: a fact stored word for word from outside content, whether recall found it or planning searched for it, reaches planning through a digest. It may ask a digest a specific question.
- **It looks things up when it needs to.** Beyond what [recall](https://github.com/leonapivato/ai-assistant/wiki/Recall) brought, planning searches memory, reads a story's summary or pulls something like the calendar, as calls on the assistant's own records.
- **It takes up what the story holds.** When a story holds an earlier plan, planning takes it up, changes it or drops it, the way a human remembers what they meant to do and reconsiders it.
- **It asks about what it had to choose.** A direct instruction covers the values the user stated or that are obvious from context; anything material planning had to choose is asked about first. The approval question is generated from the parts and limits the plan shows (see [Authority](https://github.com/leonapivato/ai-assistant/wiki/Authorizing#authority)).
- **It never substitutes.** When what the user approved turns out to be impossible, or has changed, such as a higher price, planning reports it and offers any alternative as a new question.
- **Asking what the user means and asking whether to act are different questions.** One settles the request; the other grants authority for an action.

## Explore deeper

| Page | What you'll understand |
| --- | --- |
| [Planner inputs](https://github.com/leonapivato/ai-assistant/wiki/Planner-inputs) | What the hub supplies to a planning call. |
| [Plan generation](https://github.com/leonapivato/ai-assistant/wiki/Plan-generation) | How one planning call turns its inputs into a structured plan. |
| [Read request](https://github.com/leonapivato/ai-assistant/wiki/Read-request) | The kinds of read a plan can name. |

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) | How each proposed action is checked before it runs. |
| [Acting](https://github.com/leonapivato/ai-assistant/wiki/Acting) | How the authorized actions run and what comes back. |

<details>
<summary>Sources and verification</summary>

Checked against [31c793a3](https://github.com/leonapivato/ai-assistant/commit/31c793a3) on 2026-09-27; the 2026-10-05 changes against [8fe54b36](https://github.com/leonapivato/ai-assistant/commit/8fe54b36).

- Planning as a phase of the controller, its rounds, reads as actions, timers and watches in the plan, reading stories, never reading raw outside content, asking about material choices, and cites: **Direction, not ratified** (owner, 2026-09-26 and 2026-09-27; [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller)). Details the direction leaves to the phase's design, among them what exactly planning is given, the round limit, how plans encode steps that depend on each other, and when a clarification is material, are parked on [#2593](https://github.com/leonapivato/ai-assistant/issues/2593).
- Planning is told what the activation's channel expects back, such as a reply, and decides what to do; the user can waive an expected reply for one message, and failures are still reported: **Direction, not ratified** (owner, 2026-09-28). Today a turn's answer is composed after the step runner, not planned ([ADR-0170](https://github.com/leonapivato/ai-assistant/blob/851200b5/docs/adr/0170-a-reply-is-not-a-tool-the-turn-composes-its-answer-and-the-outcome-carries-it.md)).
- What is built: a planner-and-read loop in `LearningLoop` ([`loop.py`](https://github.com/leonapivato/ai-assistant/blob/31c793a3/src/ai_assistant/orchestration/loop.py)) with bounded rounds under [ADR-0251](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0251-an-attempt-investigates-in-bounded-rounds-over-typed-read-outcomes-and-keeps-a-reserve-to-answer-with.md), where a read request sits beside the plan's steps rather than among them ([ADR-0226](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0226-the-planner-names-one-more-read-beside-its-plan-and-the-loop-services-it-into-the-supply.md)), and the plan goes on to the step runner with no return after an effect. The direction would change all three.
- A new round only for a result, a failed or unknown call, or a round's mark that another is needed, so a round that only writes a note or succeeds with nothing to follow ends the activation: **Direction, not ratified** (owner, 2026-10-08).
- A round as the model's own response, its text the message and its tool calls the steps, with no kinds of step and every rule reading the capability's declaration; calls that depend on each other in different rounds; notes for the activation; planning writing its own words, with no streaming for now: **Direction, not ratified** (owner, 2026-10-07).
- **Direction, not ratified** (owner, 2026-10-11, reviewing the phases' proposal [#2723](https://github.com/leonapivato/ai-assistant/pull/2723) against M42): planning's notes on an activation are episode notes, kept with the round and read wherever the episode is read; a round's text never claims how its own calls went, and a marked round reports them; planning names stories, episodes and notes by labels that hold for the whole activation, and a call naming one it was never shown is refused; the next round waits for every call of the round, digests included; where a record placed for the owner alone may not be shown, planning's views of stories follow understanding's, with when the summary was last tidied and how many changes have come since shown on every pass.
- **Direction, not ratified** (owner, 2026-10-11, the passes over the ADRs [#2723](https://github.com/leonapivato/ai-assistant/pull/2723) converts into): citing what it relies on is set aside until a milestone reads citations; no progress is a round with no calls; the text goes out as the round is recorded, and an event's text is kept in its episode.
- **Direction, not ratified** (owner, 2026-10-05, the phases' pass 0): planning's last round writes the report, replacing a closing phase; each round is one controller step; planning searches memory itself; verbatim outside-content memory reaches it through a digest; questions show what an answer would approve, including how a condition is checked, and are ordinary messages whose request for approval is kept in the plan (owner, 2026-10-05: questions and answers are ordinary messages, which would supersede ADR-0293 §6's options and an answer naming its question; recorded when the phases' ADRs are written); planning never substitutes for what was approved.
- **Ratified, not built**, [ADR-0292](https://github.com/leonapivato/ai-assistant/blob/8fe54b36/docs/adr/0292-a-channel-is-the-spokes-facing-one-thing-and-the-assistants-edge-is-its-own.md): planning chooses the channel and place of an output, replying where the input came from being the usual case (§7:2); inside actions are actions planning chooses (§12:1–§12:2). [ADR-0293](https://github.com/leonapivato/ai-assistant/blob/8fe54b36/docs/adr/0293-the-hubs-chat-is-a-hosted-medium-and-a-conversation-keeps-its-own-transcript.md) §6: an activation may write several messages; the question with options is set aside, as above. Today the conversation's adapter writes the composed reply as one message (§10, **Built** for the chat).
- A plan is immutable and a changed plan names the one it replaces (`supersedes`): **Built**, [ADR-0228](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0228-a-serviced-read-may-revise-the-plan-once-and-the-turn-stops-looking-at-a-bound-or-a-deadline.md), on Action plan.
- A plan grants no permission, and capability names inform proposals only: **Built**, [ADR-0211](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0211-the-planner-is-told-which-capabilities-exist-and-an-act-nothing-advertises-is-declined.md).
- The earlier Plan revision, Request lifecycle, Task lifecycle, Understanding the request and Investigating the request pages described the built loop and the retired six-phase model; they remain in the wiki's Git history.
- A note on a story and reading a story's summary, among planning's calls on the assistant's own records: **Ratified, not built**, [ADR-0300](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/docs/adr/0300-a-story-keeps-a-page-of-notes-and-where-its-matter-stands-is-worked-out-from-records.md) §10:2–§10:5 and [ADR-0303](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/docs/adr/0303-a-storys-page-is-free-notes-rewritten-whole-and-the-place-window-links-each-item-to-its-activation.md) §9, with a story's page renamed its summary by [ADR-0304](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/docs/adr/0304-a-storys-page-is-its-summary-shown-where-owner-records-are-a-lookalike-is-not-read-and-a-story-is-a-referent.md) §2:1 (checked against [5166d5bc](https://github.com/leonapivato/ai-assistant/commit/5166d5bc) on 2026-10-09).

</details>
