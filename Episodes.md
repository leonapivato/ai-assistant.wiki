[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Memory](https://github.com/leonapivato/ai-assistant/wiki/Memory) → **Episodes**

## What is an episode?

An **episode** is the assistant's experience of processing one [activation](https://github.com/leonapivato/ai-assistant/wiki/Activations): what arrived and where from, what the assistant recalled and understood, which phases ran, what it replied, and how processing ended. It is the assistant's side of the event, not only the event: what the assistant made of the input belongs to the episode as much as the input itself. The episode exists from the moment the activation is admitted, builds up as the phases run, and once processing ends it is fixed and never changed, the way a human's memory of an event is fixed once the event is over while their reading of it can change. Episodes are the assistant's episodic memory: the short-term windows, recall, [stories](https://github.com/leonapivato/ai-assistant/wiki/Stories) and the observer all read them.

```mermaid
flowchart LR
    A["An activation"] -->|"admitted:<br/>the episode opens"| P["The phases<br/>add to it as each ends"]
    P -->|"frozen<br/>when processing ends"| E["Episode"]
    E --> W["Channel and episode windows<br/>short-term memory"]
    E --> R["Recall<br/>long-term memory"]
    E --> S["Stories<br/>link episodes that belong together"]
    E --> O["Observer"]
    click A "https://github.com/leonapivato/ai-assistant/wiki/Activations"
    click R "https://github.com/leonapivato/ai-assistant/wiki/Recall"
    click S "https://github.com/leonapivato/ai-assistant/wiki/Stories"
    classDef unbuilt stroke-dasharray: 5 5
    class R,S,O unbuilt
```

## What an episode holds

| Part | What it holds |
| --- | --- |
| **The input** | Exactly what arrived: typed text as typed, speech as its transcript, and any context attached to it. Audio itself is never kept. |
| **Where it came from** | The channel and the place within it, the spokes the input came through, and its author, all stated by the hub, so a report received is never mistaken for something the user said. |
| **What was understood** | Every [understanding](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) version the activation produced, or why it has none. |
| **What was recalled** | What [recall](https://github.com/leonapivato/ai-assistant/wiki/Recall) found, or that it found nothing or failed, with an excerpt of each memory so the record stays readable after the memory is deleted. |
| **Which phases ran** | Each step the [controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) ran, the rule that made it due, and how it ended, closed by the rule that ended processing. |
| **The response** | What the assistant wrote, as it was produced, including a partial one. An activation may write several messages. |
| **How it ended** | A status (completed, waiting, failed or interrupted) and a reason, chosen from the actual ending, such as the user stopping it. |

## Rules

- **Open, then frozen.** An episode is written when its activation is admitted, extended as each phase ends, and frozen when processing ends; after that it never changes. While it is open, nothing is rewritten, only added to. A later activation has its own episode and never rewrites an earlier one. Links between episodes can move; the episodes themselves do not.
- **An open episode is not yet an episode to read.** Recall, the windows and every other read that feeds a model pass over it until it is frozen. What other activations may see of work still running is shown apart, marked in progress, beside the windows ([Concurrent activations](https://github.com/leonapivato/ai-assistant/wiki/Concurrent-activations)); inspection shows the open episode itself.
- **One activation, one episode.** Retries, reads, planning rounds and tool calls inside an activation all belong to its episode. A later input, even an answer to a question the episode asked, starts another.
- **A log, read through current views.** While the activation runs, each phase's result is added in the order it arrived and nothing is overwritten: a phase that runs again adds a new result beside the earlier one, as understanding adds versions. Phases and the controller's rules read current views of it, such as the latest understanding.
- **A record, not a proof.** A recorded reply says what was produced, not that anyone received it. "Completed" says processing ended normally, not that the user's aim was achieved. The status is never taken from model text.
- **No authority.** Nothing in an episode grants permission or consent. An approval is the user's own record, stored when they give it, and whether it still stands is read from that record, found through the story.
- **Outside content stays outside.** Later readers see an event's episode through its understanding, marked as a report received, never through its raw input.
- **A crash leaves an honest record.** An activation cut short by a crash keeps its open episode, with the phases it got through, and the next start closes it as interrupted because the hub stopped. A restart never invents an episode that was not opened. What must survive a crash is still not left to the episode: Effects of actions in the world and timers are written durably as they happen, as their own records pointing at the story, not at the end.
- **Kept until forgotten.** An episode is kept until it is forgotten, unless a deployment sets a retention period. Forgetting it removes every part, input and context included, and forgetting an open episode ends its capture.

## Example

In the [Riverside example](https://github.com/leonapivato/ai-assistant/wiki/Riverside-example), the parks service's closure notice arrives on an event channel. Its episode holds the notice's text, the event channel as its source, the understanding "Riverside campground is closed because the access road flooded", no reply, and the status completed. When the user later says "Riverside is closed", the episode window shows that notice as a report received, and understanding can connect the two.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Activations](https://github.com/leonapivato/ai-assistant/wiki/Activations) | What an activation is, and whose input carries authority. |
| [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) | How the phases that build an episode are chosen, one after another. |
| [Episode window](https://github.com/leonapivato/ai-assistant/wiki/Episode-window) | The recent episodes, across channels, that understanding reads directly. |
| [Stories](https://github.com/leonapivato/ai-assistant/wiki/Stories) | How episodes that belong together are linked, and why the links move while episodes do not. |

<details>
<summary>Sources and verification</summary>

Checked against [31c793a3](https://github.com/leonapivato/ai-assistant/commit/31c793a3) on 2026-09-27; the 2026-10-05 changes against [8fe54b36](https://github.com/leonapivato/ai-assistant/commit/8fe54b36).

On 2026-10-04 the page was brought up to [032b30d1](https://github.com/leonapivato/ai-assistant/commit/032b30d1), the shared cutover of #2613's steps 2 and 3, deployed and live-checked the same day:

- Where the input came from, user or outside, stated by the hub at admission and fixed on the episode: **Built**, [ADR-0284](https://github.com/leonapivato/ai-assistant/blob/032b30d1/docs/adr/0284-an-episode-is-the-experience-of-processing-its-activation.md) §2 (`InputOrigin`).
- Open from admission, extended as each stage ends with nothing rewritten, frozen by the end entry: **Built**, [ADR-0286](https://github.com/leonapivato/ai-assistant/blob/032b30d1/docs/adr/0286-an-episode-is-open-while-its-activation-runs-and-frozen-when-it-ends.md) §1–§4, for resumes too (§9). An open episode is passed over by every read that feeds a model and shown in inspection as in progress: §6 and §11. A restart closes what it finds open as interrupted, `hub_stopped`: §7. Forgetting an open episode ends its capture: §8. The controller and stages still read the in-memory working episode; reading the stored one is [#2598](https://github.com/leonapivato/ai-assistant/issues/2598).
- Kept until forgotten by default, with a deployment's retention setting still honoured: **Built**, [ADR-0287](https://github.com/leonapivato/ai-assistant/blob/032b30d1/docs/adr/0287-episodes-are-kept-until-forgotten-and-the-transcript-archive-is-retired.md) §1. Forgetting keeps its earlier rules (§4): a belief citing a forgotten episode keeps the id, and the fuller cascade is deferred.

The claims below were checked against 31c793a3 and are superseded where the lines above say otherwise; ADR-0275 §8's "recorded when processing ends" is replaced by ADR-0286.

On 2026-10-01 the page moved under [Memory](https://github.com/leonapivato/ai-assistant/wiki/Memory) and its opening was reframed around the episode as the assistant's experience of processing an activation (owner, 2026-10-01). The framing changes no claim below, which keep their checked revision.

- An episode per activation, written once when processing ends, never updated; everything under one admission belongs to it: **Built**, [ADR-0275](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0275-an-episode-records-one-activation-after-processing-ends.md) §1, §2 and §8. `resume` of parked work is an activation without a channel (`RecordedResumeTrigger`).
- The input, attached context and channel, with no audio kept: **Built**, ADR-0275 §4 (`RecordedChannelTrigger`, `RecordedSpeechInput`).
- Episodes indexed by channel and place and recording the spokes an input came through, and every input carrying its author: **Ratified, not built**, [ADR-0292](https://github.com/leonapivato/ai-assistant/blob/8fe54b36/docs/adr/0292-a-channel-is-the-spokes-facing-one-thing-and-the-assistants-edge-is-its-own.md) §5:1–§5:2, §10:5. A stopped activation ends `interrupted / stopped`: **Built**, [ADR-0297](https://github.com/leonapivato/ai-assistant/blob/8fe54b36/docs/adr/0297-a-stop-is-marked-on-the-activation-and-recorded-where-claims-are-decided.md) §4. Several messages per activation: **Ratified**, [ADR-0293](https://github.com/leonapivato/ai-assistant/blob/8fe54b36/docs/adr/0293-the-hubs-chat-is-a-hosted-medium-and-a-conversation-keeps-its-own-transcript.md) §6. An approval being the user's own stored record: **Direction, not ratified** (owner, 2026-10-05).
- The response as produced, and status and reason from the actual ending, never from model text; "completed" is not goal achievement: **Built**, ADR-0275 §5.
- Understanding versions or an omission: **Built**, [ADR-0276](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0276-an-activation-is-understood-before-it-is-associated-and-the-understanding-is-retained-with-its-episode.md) §7, bounded at 8 versions with the latest never dropped.
- Which phases ran, in order, with the rule that made each due and its outcome: **Built**, [ADR-0280](https://github.com/leonapivato/ai-assistant/blob/d974519b/docs/adr/0280-an-activation-controller-runs-the-stages-by-rules-and-records-every-choice-with-the-episode.md) §6, which records the controller's *stages*; a stage may or may not map one to one onto a phase.
- What was recalled: **Built**, [ADR-0281](https://github.com/leonapivato/ai-assistant/blob/d974519b/docs/adr/0281-recall-runs-before-understanding-and-understanding-reads-what-it-found.md) §6, as one recall result per activation. Every phase's result kept in order, a phase that runs again adding a result beside the earlier one, read through current views: **Direction, not ratified** (owner, 2026-09-29); today understanding keeps versions (ADR-0276 §7) and recall keeps one result.
- No authority from an episode's contents; retention under `episode_retention` and forgetting every field: **Built**, ADR-0275 §9.
- A restart never fabricates episodes: **Built**, ADR-0275 §8. Effects and timers written durably as they happen: **Direction, not ratified** (owner, 2026-09-27; [#2584](https://github.com/leonapivato/ai-assistant/issues/2584) holds the open details).
- Outside content read through its understanding: **Built**, for the episode window (ADR-0276 §4's projection) and for recall (ADR-0281 §6).
- In the code an episode also carries `ActivationLinks` (goal, attempt, question, park); under the stories direction, links between activations belong to stories instead.

</details>
