[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Memory](https://github.com/leonapivato/ai-assistant/wiki/Memory) → **Episodes**

## What is an episode?

An **episode** is the assistant's experience of processing one [activation](https://github.com/leonapivato/ai-assistant/wiki/Activations): what arrived and where from, what the assistant recalled and understood, which phases ran, what it replied, and how processing ended. It is the assistant's side of the event, not only the event: what the assistant made of the input belongs to the episode as much as the input itself. The episode builds up as the phases run, and once processing ends it is fixed and never changed, the way a human's memory of an event is fixed once the event is over while their reading of it can change. Episodes are the assistant's episodic memory: the short-term windows, recall, [stories](https://github.com/leonapivato/ai-assistant/wiki/Stories) and the observer all read them.

```mermaid
flowchart LR
    A["An activation"] --> P["The phases<br/>add to it as they run"]
    P -->|"written once,<br/>when processing ends"| E["Episode"]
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
| **Where it came from** | The channel, stated by the hub, so an episode from an event channel is a report received, never something the user said. |
| **What was understood** | Every [understanding](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) version the activation produced, or why it has none. |
| **What was recalled** | What [recall](https://github.com/leonapivato/ai-assistant/wiki/Recall) found, or that it found nothing or failed, with an excerpt of each memory so the record stays readable after the memory is deleted. |
| **Which phases ran** | Each step the [controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) ran, the rule that made it due, and how it ended, closed by the rule that ended processing. |
| **The response** | The whole reply or summary as it was produced, including a partial one. |
| **How it ended** | A status (completed, waiting, failed or interrupted) and a reason, chosen from the actual ending. |

## Rules

- **Written once.** An episode is recorded when processing ends and never updated. A later activation has its own episode and never rewrites an earlier one. Links between episodes can move; the episodes themselves do not.
- **One activation, one episode.** Retries, reads, planning rounds and tool calls inside an activation all belong to its episode. A later input, even an answer to a question the episode asked, starts another.
- **A log, read through current views.** While the activation runs, each phase's result is added in the order it arrived and nothing is overwritten: a phase that runs again adds a new result beside the earlier one, as understanding adds versions. Phases and the controller's rules read current views of it, such as the latest understanding.
- **A record, not a proof.** A recorded reply says what was produced, not that anyone received it. "Completed" says processing ended normally, not that the user's aim was achieved. The status is never taken from model text.
- **No authority.** Nothing in an episode grants permission or consent. A recorded approval is a historical fact; whether it still stands is read from the story it belongs to.
- **Outside content stays outside.** Later readers see an event's episode through its understanding, marked as a report received, never through its raw input.
- **What must survive a crash is not left to the episode.** An activation cut short by a crash may leave no episode, and a restart never invents one. Effects of actions in the world and timers are written durably as they happen, as their own records pointing at the story, not at the end.
- **Kept and forgotten as a whole.** An episode is kept for the episode retention period, and forgetting it removes every part, input and context included.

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

Checked against [31c793a3](https://github.com/leonapivato/ai-assistant/commit/31c793a3) on 2026-09-27.

On 2026-10-01 the page moved under [Memory](https://github.com/leonapivato/ai-assistant/wiki/Memory) and its opening was reframed around the episode as the assistant's experience of processing an activation (owner, 2026-10-01). The framing changes no claim below, which keep their checked revision.

- An episode per activation, written once when processing ends, never updated; everything under one admission belongs to it: **Built**, [ADR-0275](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0275-an-episode-records-one-activation-after-processing-ends.md) §1, §2 and §8. `resume` of parked work is an activation without a channel (`RecordedResumeTrigger`).
- The input, attached context and channel, with no audio kept: **Built**, ADR-0275 §4 (`RecordedChannelTrigger`, `RecordedSpeechInput`).
- The response as produced, and status and reason from the actual ending, never from model text; "completed" is not goal achievement: **Built**, ADR-0275 §5.
- Understanding versions or an omission: **Built**, [ADR-0276](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0276-an-activation-is-understood-before-it-is-associated-and-the-understanding-is-retained-with-its-episode.md) §7, bounded at 8 versions with the latest never dropped.
- Which phases ran, in order, with the rule that made each due and its outcome: **Built**, [ADR-0280](https://github.com/leonapivato/ai-assistant/blob/d974519b/docs/adr/0280-an-activation-controller-runs-the-stages-by-rules-and-records-every-choice-with-the-episode.md) §6, which records the controller's *stages*; a stage may or may not map one to one onto a phase.
- What was recalled: **Built**, [ADR-0281](https://github.com/leonapivato/ai-assistant/blob/d974519b/docs/adr/0281-recall-runs-before-understanding-and-understanding-reads-what-it-found.md) §6, as one recall result per activation. Every phase's result kept in order, a phase that runs again adding a result beside the earlier one, read through current views: **Direction, not ratified** (owner, 2026-09-29); today understanding keeps versions (ADR-0276 §7) and recall keeps one result.
- No authority from an episode's contents; retention under `episode_retention` and forgetting every field: **Built**, ADR-0275 §9.
- A restart never fabricates episodes: **Built**, ADR-0275 §8. Effects and timers written durably as they happen: **Direction, not ratified** (owner, 2026-09-27; [#2584](https://github.com/leonapivato/ai-assistant/issues/2584) holds the open details).
- Outside content read through its understanding: **Built**, for the episode window (ADR-0276 §4's projection) and for recall (ADR-0281 §6).
- In the code an episode also carries `ActivationLinks` (goal, attempt, question, park); under the stories direction, links between activations belong to stories instead.

</details>
