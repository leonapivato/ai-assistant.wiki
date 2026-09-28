[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → **Model calls**

## What may a model call read, and how many are made?

The [controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) never calls a model; the phases do. These rules hold for every model call a phase makes: what it may read, where its context comes from, what it must cite, and when a judgment earns a call of its own.

## What each call may read

1. **A call that can choose actions never reads raw outside content.** Outside content passes through exactly one of two readers when it enters: [understanding](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) for an activation's input and [digesting](https://github.com/leonapivato/ai-assistant/wiki/Digesting) for a read's result. Neither can choose actions. Everything else sees only their records, which keep the mark of where the content came from.
2. **The hub provides the context.** Phases do not fetch their own; the hub assembles it from the [episode](https://github.com/leonapivato/ai-assistant/wiki/Episodes), the [stories](https://github.com/leonapivato/ai-assistant/wiki/Stories) and the stores.
3. **Every model call cites what it relies on,** by labels the hub checks against what it supplied. The episode keeps apart what was available, what the model cited and what processing linked. A cite is the model's own account, not proof of influence; the observer, explanations and salience use cites, and no safety rule depends on them alone.

## How many calls

A judgment gets its own call only when it is a different judgment, runs under different trust, loops, or is often skipped. Latency matters more than the number of calls, so calls run in parallel where they can.

| Activation | Calls |
| --- | --- |
| A quick question, such as the time | 2: understanding and planning |
| Comparing a few campsites from the web | About 5: understanding, planning, digesting per page in parallel, planning again |
| An event that joins no story and needs nothing | 1: understanding |

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Outside-content lineage](https://github.com/leonapivato/ai-assistant/wiki/Outside-content-lineage) | The built tracking of where content came from. |

<details>
<summary>Sources and verification</summary>

Checked against [851200b5](https://github.com/leonapivato/ai-assistant/commit/851200b5) on 2026-09-28.

- Every rule on this page: **Direction, not ratified** (owner, 2026-09-26 and 2026-09-27).
- Cites and the available / cited / linked distinction follow [#2528](https://github.com/leonapivato/ai-assistant/issues/2528). New referent kinds for recalled items, story links and cites change `ActivationUnderstanding` ([ADR-0276](https://github.com/leonapivato/ai-assistant/blob/851200b5/docs/adr/0276-an-activation-is-understood-before-it-is-associated-and-the-understanding-is-retained-with-its-episode.md) §2) and need an ADR.

</details>
