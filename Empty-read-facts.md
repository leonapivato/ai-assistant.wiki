[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) → [Planner inputs](https://github.com/leonapivato/ai-assistant/wiki/Planner-inputs) → **Empty read facts**

**What does an empty-read fact tell the planner?**

An **empty-read fact** tells a revised planning call that a particular structured read from this turn completed and returned no records. It carries the planner's earlier ask back unchanged. It adds no memory record and makes no claim that the requested information cannot exist.

This input is called `empty_reads`. It is empty on the turn's first planning call.

## Example

Suppose the first proposal asks for conversations recorded during March:

```json
{
  "read_request": {
    "structured": {
      "start": "2026-03-01T00:00:00+00:00",
      "end": "2026-04-01T00:00:00+00:00"
    }
  }
}
```

This is an illustrative model-response excerpt. The interval includes its start and excludes its end. It concerns when the conversations were recorded.

If the read qualifies and returns no records, the next planning call is told, in effect: “The structured read for that interval returned nothing.” The original filters are preserved. It is not told that no March discussion ever happened, how many records the store holds, or how much read budget remains.

The planner may propose a different request if a revision is allowed. The hub does not automatically widen the interval.

## Which results qualify?

| Result | Empty-read fact? |
| --- | --- |
| Structured read was reached with room in the record allowance; its store call completed and returned zero records; servicing completed successfully | Yes. |
| Records were returned, but all were already in the supplied evidence | No. The read was not empty. |
| Read was skipped, refused, or never reached because its allowance was exhausted | No. No empty result was established. |
| Servicing failed or was partial | No. |
| Web search or another read kind returned nothing | No. This input's qualifying kind is structured read. |

## What it changes

A qualifying fact can satisfy the new-information condition for [Plan revision](https://github.com/leonapivato/ai-assistant/wiki/Plan-revision) even without adding a record. The other conditions still apply, including successful servicing, the operation's limits, remaining time, and the maximum of one revision per turn.

The fact carries the previous ask, not a replacement ask, a store count, a new record, or a record identifier. It lets the planner reconsider its proposal while preserving the meaning of the earlier result.

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Read request](https://github.com/leonapivato/ai-assistant/wiki/Read-request) | Definition and examples of structured asks. |
| [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) | Why empty, refused, skipped, and failed reads are different. |
| [Plan revision](https://github.com/leonapivato/ai-assistant/wiki/Plan-revision) | How a qualifying empty read fits the revision conditions. |

<details>
<summary>Sources and verification</summary>

Design and implementation inspected at [4e150836](https://github.com/leonapivato/ai-assistant/commit/4e150836f0a3b95352d36ce98bd41b123aecfef9), on 2026-09-10. Source review; examples are illustrative.

- [ADR-0240](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0240-the-planner-asks-by-window-and-label-and-an-empty-structured-read-sends-it-back-to-plan.md) §§6–7 defines the exact empty-result condition and the unchanged-ask carrier. It partially supersedes [ADR-0228](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0228-a-serviced-read-may-revise-the-plan-once-and-the-turn-stops-looking-at-a-bound-or-a-deadline.md) §2's new-record condition while retaining all other revision conditions and the one-revision limit.
- Checked against [empty-read rendering](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/planning/planner.py), [structured-read servicing](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/reads.py), and [revision eligibility and planner inputs](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/loop.py). The table concerns the planner's input, not all read audit outcomes.

</details>
