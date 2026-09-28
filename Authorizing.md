[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → **Authorizing**

## How does the assistant decide whether an action may run?

**Authorizing** is the phase that checks each action a plan proposes against the authority the user has given, before anything runs. It decides by rule, with no model call: an action the user's authority covers goes on to [acting](https://github.com/leonapivato/ai-assistant/wiki/Acting); one that needs the user's say sends processing back to [planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) to ask; one that policy forbids does not run. Like a human who checks what they were actually asked to do before spending someone else's money, it looks at what was agreed, not at how convincing the plan sounds.

```mermaid
flowchart LR
    P["A plan's actions"] --> Z["Authorizing<br/>by rule, no model"]
    S["The story's current approvals"] --> Z
    R["Policy and outside-content lineage"] --> Z
    Z -->|"covered"| X["Acting"]
    Z -->|"needs the user"| Q["Back to planning<br/>to ask"]
    Z -->|"forbidden"| N["Not run"]
    click X "https://github.com/leonapivato/ai-assistant/wiki/Acting"
    click Q "https://github.com/leonapivato/ai-assistant/wiki/Planning"
    classDef unbuilt stroke-dasharray: 5 5
    class S unbuilt
```

## What it checks

| Check | What it asks |
| --- | --- |
| **The user's authority** | Does a direct instruction or a current approval in the activation's [story](https://github.com/leonapivato/ai-assistant/wiki/Stories) cover this action and its values? Who can grant authority is on [Controller → Authority](https://github.com/leonapivato/ai-assistant/wiki/Controller#authority). |
| **Policy** | Does the hub's policy allow this kind of action at all, and does it require the user to confirm? |
| **Where the values came from** | Did outside content choose what, where or to whom? If so, the action needs the user, with those values shown plainly ([Outside-content lineage](https://github.com/leonapivato/ai-assistant/wiki/Outside-content-lineage)). |

## Rules

- **By rule, never by judgment.** Models propose; authorizing decides. Nothing written inside the activation can talk it into allowing an action.
- **Checked again at the last moment.** The current approval is rechecked after acting takes the lock on the thing acted on, so a cancel that arrived in the meantime still stops the action.
- **A refusal asks nothing.** An action policy forbids is not turned into a question.
- **No approval by default.** When the user cannot be asked, an action that needs them does not run.
- **Recorded before it runs.** The decision is recorded and read back before the action is invoked, and a recorded allow is not a standing grant for later actions.

## Explore deeper

| Page | What you'll understand |
| --- | --- |
| [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) | How a policy ruling, its record and the user's answer fit together. |
| [Outside-content lineage](https://github.com/leonapivato/ai-assistant/wiki/Outside-content-lineage) | How the hub tracks outside content and where it makes an action ask. |
| [Web search authorization](https://github.com/leonapivato/ai-assistant/wiki/Web-search-authorization) | The checks on sending a query to a search provider. |

## Related pages

| Page | What you'll understand |
| --- | --- |
| [Stories](https://github.com/leonapivato/ai-assistant/wiki/Stories) | Where approvals live, and why removing authority is free while restoring it needs the user. |

<details>
<summary>Sources and verification</summary>

Checked against [31c793a3](https://github.com/leonapivato/ai-assistant/commit/31c793a3) on 2026-09-27.

- Authorizing as a controller phase, deciding by rule from the story's current approvals, the recheck after the lock, and outside content deciding whether but never what, where or to whom: **Direction, not ratified** (owner, 2026-09-27; [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller#authority)). How it computes the current approvals from a story, the question's parts and limits, and where tool selection sits are left to the phase's design ([#2593](https://github.com/leonapivato/ai-assistant/issues/2593)).
- A policy ruling per call, a deny asking no question, no default approval, and the decision recorded and read back before invocation: **Built**, on [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) and [Permission decision](https://github.com/leonapivato/ai-assistant/wiki/Permission-decision). An authorisation is spent by the act it authorises: **Built**, [ADR-0192](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0192-an-authorisation-is-spent-by-the-act-it-authorises-and-the-trail-gains-an-invocation-row.md).
- Built approval binds to one exact call ([ADR-0148](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0148-an-egress-call-is-authorised-as-one-whole-and-nothing-in-it-moves-after-the-ruling.md)); the direction's approval of parts and limits would supersede that binding.

</details>
