[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → **Digesting**

## What does digesting do?

**Digesting** is the phase that reads outside content a read brought back, such as a web page, and turns it into **evidence**: what the content says that bears on the activation, marked with where it came from. It is one of the two readers that see raw outside content, alongside [understanding](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation), and it cannot choose actions. [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) sees the evidence, never the raw content.

```mermaid
flowchart LR
    X["Acting<br/>a result carrying outside text"] --> D["Digesting<br/>one call per result"]
    D -->|"evidence, marked<br/>with its source"| P["Planning"]
    click X "https://github.com/leonapivato/ai-assistant/wiki/Acting"
    click P "https://github.com/leonapivato/ai-assistant/wiki/Planning"
    classDef unbuilt stroke-dasharray: 5 5
    class D unbuilt
```

## Rules

- **It cannot choose actions.** What it produces is evidence, which planning may use and authorizing still checks.
- **One call per result carrying outside text.** What goes to a digest is the text someone other than the user or the assistant wrote: all of a web page, only the outside records of a memory search. Several are digested in parallel; the rest of a result, such as a forecast's values or the user's own notes, goes straight to planning. The call covers that result's outside records together, and a record whose writer is not known counts as outside.
- **The mark of where it came from stays.** Evidence carries the source it was drawn from, so outside content never passes as the user's own words.
- **Every digest answers a question.** A call whose result may carry outside text always says what it is looking for, such as the price, availability and cancellation terms, and the digest answers that. An outside fact that [recall](https://github.com/leonapivato/ai-assistant/wiki/Recall) finds has no call behind it, so its digest answers what understanding said the input means. The content reaches it as quoted source data, and finding nothing that answers is an answer.
- **Planning may ask again.** A follow-up question about a result already read is a call that digests the same stored result again; nothing is remembered between calls.
- **Long content is read in parts,** digested in parallel, and their evidence put together.
- **Evidence is plain.** Each item is what the content says that bears on the question, where it came from, and a mark that it came from outside. It reaches a [story](https://github.com/leonapivato/ai-assistant/wiki/Stories) only through what planning writes from it, and keeps its mark there.
- **A digest that fails** tells planning it could not read that result; planning never gets the raw content instead.
- **Memory from outside content is digested too.** A fact stored word for word from outside content reaches planning through a digest, like a read's unstructured result. Recall's outside records, from both runs, go into one digest after the second run, which answers what understanding said the input means.

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Acting](https://github.com/leonapivato/ai-assistant/wiki/Acting) | Where read results come from. |
| [Model calls](https://github.com/leonapivato/ai-assistant/wiki/Model-calls) | Why outside content reaches only understanding and digesting. |
| [Outside-content lineage](https://github.com/leonapivato/ai-assistant/wiki/Outside-content-lineage) | How the hub tracks where content came from. |

<details>
<summary>Sources and verification</summary>

Checked against [851200b5](https://github.com/leonapivato/ai-assistant/commit/851200b5) on 2026-09-28; the 2026-10-05 changes against [8fe54b36](https://github.com/leonapivato/ai-assistant/commit/8fe54b36).

- Digesting as a phase, one call per unstructured result, evidence to planning, and planning never reading raw outside content: **Direction, not ratified** (owner, 2026-09-26 and 2026-09-27). Its details are left to the phase's design ([#2593](https://github.com/leonapivato/ai-assistant/issues/2593)).
- The question carried by the call itself, long content in parts, evidence as text, source and outside mark only, and a failed digest never passing raw content on: **Direction, not ratified** (owner, 2026-10-07).
- Every digest taking a question, follow-ups as further digest calls on the stored result with no state between calls, and outside-content memory digested before planning reads it: **Direction, not ratified** (owner, 2026-10-05, the phases' pass 0).
- **Direction, not ratified** (owner, 2026-10-11, the passes over the ADRs [#2723](https://github.com/leonapivato/ai-assistant/pull/2723) converts into): one digest per result over its outside records, an unknown writer counting as outside; the content as quoted source data; an empty answer allowed; recall's outside records in one digest after the second run; follow-ups naming the stored result by its label.
- Nothing like it is built: today a serviced read's result goes into the planner's supply ([ADR-0226](https://github.com/leonapivato/ai-assistant/blob/851200b5/docs/adr/0226-the-planner-names-one-more-read-beside-its-plan-and-the-loop-services-it-into-the-supply.md)).
- Evidence reaching a story only through what planning writes from it, marked there: checked against [5166d5bc](https://github.com/leonapivato/ai-assistant/commit/5166d5bc) on 2026-10-09. What the earlier sentence called a story's page is its summary, beside its notes ([ADR-0304](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/docs/adr/0304-a-storys-page-is-its-summary-shown-where-owner-records-are-a-lookalike-is-not-read-and-a-story-is-a-referent.md) §2:1); a note planning writes is marked when its activation read outside content, and a summary is marked when its tidy-up read a marked note or the episode of such an activation ([ADR-0303](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/docs/adr/0303-a-storys-page-is-free-notes-rewritten-whole-and-the-place-window-links-each-item-to-its-activation.md) §3:1–§3:4, **Built** for the marks; planning's notes **Ratified, not built**, [ADR-0300](https://github.com/leonapivato/ai-assistant/blob/5166d5bc/docs/adr/0300-a-story-keeps-a-page-of-notes-and-where-its-matter-stands-is-worked-out-from-records.md) §10:2); raw outside content never reaches a story (ADR-0300 §4:1).

</details>
