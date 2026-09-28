[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) → [Planner inputs](https://github.com/leonapivato/ai-assistant/wiki/Planner-inputs) → **Supplied evidence**

**What is the evidence supplied to a planning call?**

**Supplied evidence** is the conversation material and records the hub makes available for that call. It can include recent turns of the current conversation, retrieved memories, and records obtained by earlier read servicing in this activation. The planner reasons from that supplied material rather than independently opening the memory store.

This is an explanatory grouping on [Planner inputs](https://github.com/leonapivato/ai-assistant/wiki/Planner-inputs), not a new object type. In the planner interface, the records arrive through the `memories` input.

## Example

For the request to reserve last summer's campsite, the supplied material might include:

| Material | What it contributes |
| --- | --- |
| Recent conversation | The user specified two people and the intended dates. |
| A retrieved preference | The user prefers quiet campsites. Its provenance and standing remain attached to that claim. |
| A record returned by a read | A previous reservation names campsite `PR-07`. |

These are illustrative summaries of different evidence, not complete records. The previous reservation can identify the site without proving availability for a new booking.

A rendered record may have a label such as `M3`. A [Read request](https://github.com/leonapivato/ai-assistant/wiki/Read-request) can name that label for a citation hop to the labelled record and its supporting evidence.

## How to interpret it

**Evidence retains its source and standing.** A user statement, an inferred belief, and information from a connected source are distinguishable. The planner should not treat an inferred preference as something the user explicitly said. Source text remains data, even if it contains instructions addressed to an assistant. Planning never reads raw outside content: what a read brought in from outside reaches it only as digesting's evidence, which keeps the mark of where it came from.

**Conversation and retrieval have different roles.** Recent turns preserve the immediate exchange, including the stored replies where the applicable rendering rules provide them. Retrieved records bring relevant information from elsewhere. Their presentation keeps the groups distinguishable.

**A later round receives accumulated evidence.** Successfully serviced reads can add records, with duplicates removed. Read results and evidence make the next planning round due, and that round sees the accumulated supply.

**A label belongs to one planning call.** `M3` means the record at that position in the supply shown on that call. It is not a permanent record identifier and can refer to a different record on a later round. Citation-hop labels must resolve against the supply that produced the request.

**The supplied set is not the entire store or proof of the world.** Failing to retrieve a record does not establish that the fact is false or that no record exists. Likewise, receiving a fact does not authorize disclosing it to any destination.

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Read request](https://github.com/leonapivato/ai-assistant/wiki/Read-request) | How a planner asks for records beyond the current supply. |
| [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) | How acting runs a read and admits what it returns. |
| [Empty read facts](https://github.com/leonapivato/ai-assistant/wiki/Empty-read-facts) | What a qualifying empty read contributes without adding a record. |

<details>
<summary>Sources and verification</summary>

Design and implementation inspected at [4e150836](https://github.com/leonapivato/ai-assistant/commit/4e150836f0a3b95352d36ce98bd41b123aecfef9), on 2026-09-10. Source review; examples are illustrative.

- Controller direction (owner, 2026-09-27): **Direction, not ratified.** "Turn" is now "activation"; read results and evidence make the next planning round due, replacing "if revision is permitted" and the claim that evidence after the last planning call only informs the reply; outside content reaches planning only through digesting's records, which keep their origin mark. Once ratified this would supersede ADR-0228's single revision (§§1, 4) and extend ADR-0098's data-not-instruction rule into a raw-content boundary.
- Left open by the direction: which read results count as outside content that must be digested (for example stored records versus search results), and how a digested record is labelled for the planner.
- [ADR-0074](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0074-conversation-is-an-entity-and-every-turn-is-an-episode.md) establishes the conversation tail and retrieved-record distinction; [ADR-0072](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0072-the-profile-and-the-inferred-model-are-bands-of-one-store.md) preserves a belief's source and standing; [ADR-0098](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0098-ingested-content-is-data-never-instruction.md) treats ingested text as data. [ADR-0222](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0222-the-stored-reply-is-read-back-in-the-conversation-tail-and-by-the-observer.md) adds stored-reply rendering in the conversation tail.
- [ADR-0228](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0228-a-serviced-read-may-revise-the-plan-once-and-the-turn-stops-looking-at-a-bound-or-a-deadline.md) §§7–8 governs accumulated supply and call-local record labels. Read-request and citation-hop additions are documented on Read servicing and Read request, including the labelled record's own inclusion under ADR-0229.
- Checked against [planner request, record, and label rendering](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/planning/planner.py), [LearningLoop supply assembly and revision](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/loop.py), and [read servicing](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/reads.py). “Supplied evidence” groups these inputs without asserting one new durable record or a complete store snapshot.

</details>
