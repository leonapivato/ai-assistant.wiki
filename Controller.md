[Home](https://github.com/leonapivato/ai-assistant/wiki/) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → **Controller**

## How does the hub take an activation through its phases?

The **controller** is the part of the hub that takes each [activation](https://github.com/leonapivato/ai-assistant/wiki/Activations) through its phases. Each phase does one job, adds what it found to the activation's episode and hands back. The controller then decides by rules which phase runs next, much as a human's attention moves from one task to the next once the last one is done. The first phase is **understanding**.

*Placeholder: this page will describe the controller and all the phases together once the phases after the first are designed.*

## Explore deeper

| Page | What you'll understand |
| --- | --- |
| [Understanding an activation](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) | Phase 1: how the hub works out what an activation is from the context it has at hand. |
| [Riverside example](https://github.com/leonapivato/ai-assistant/wiki/Riverside-example) | One situation followed across the phases. |

<details>
<summary>Sources and verification</summary>

- The controller, choosing the next phase by rules and reading a phase's answer wherever a rule needs judgment: **Direction, not ratified** (owner, 2026-09-26). The engine runs a fixed order of stages at [82bfcbe0](https://github.com/leonapivato/ai-assistant/commit/82bfcbe0): routing, understanding, goal association and planning on a conversation, and the event summary on an event (ADR-0276 §5). Its code name is planned as `ActivationController` in `orchestration/`, next to the `*Stage` classes that implement the phases.

</details>
