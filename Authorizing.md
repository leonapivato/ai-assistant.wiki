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

## Authority

**Only the user's own input grants authority,** and judgment can always take it away but never add it.

| The user… | What it authorizes |
| --- | --- |
| Gives a direct instruction | The action it names, with the values the user stated or that are obvious from context. Anything material planning had to choose is asked about first. |
| Says yes to a question | One approval for each part the question showed, each spent by its own effect. Limits shared across parts, such as a total budget, are checked across the group. |

**Approval covers the end result, not each step.** The question is generated from its parts and limits, so what the user saw is what gets checked. Inside those limits, planning chooses the steps freely. An effect that is not one of the parts shown needs a new approval.

**Outside content decides whether, never what, where or to whom.** A condition the user set can be checked against outside content, such as a forecast. The destination, recipient and amounts come from the user. Outside content may suggest them, but only as a question that shows them plainly.

**The current approvals are computed by rule from the story,** checked again just before acting.

## What it checks

| Check | What it asks |
| --- | --- |
| **The user's authority** | Does a direct instruction or a current approval in the activation's [story](https://github.com/leonapivato/ai-assistant/wiki/Stories) cover this action and its values? |
| **Policy** | Does the hub's policy allow this kind of action at all, and does it require the user to confirm? |
| **Where the values came from** | Did outside content choose what, where or to whom? If so, the action needs the user, with those values shown plainly ([Outside-content lineage](https://github.com/leonapivato/ai-assistant/wiki/Outside-content-lineage)). |

## Rules

- **By rule, never by judgment.** Models propose; authorizing decides. Nothing written inside the activation can talk it into allowing an action.
- **Checked again at the last moment.** The current approval is rechecked after acting takes the lock on the thing acted on, so a cancel that arrived in the meantime still stops the action.
- **A refusal asks nothing.** An action policy forbids is not turned into a question.
- **No approval by default.** When the user cannot be asked, an action that needs them does not run.
- **Nothing acts in the world before authority covers it.**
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

- Authorizing as a controller phase, deciding by rule from the story's current approvals, the recheck after the lock, and outside content deciding whether but never what, where or to whom: **Direction, not ratified** (owner, 2026-09-27; [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller)). How it computes the current approvals from a story, the question's parts and limits, and where tool selection sits are left to the phase's design ([#2593](https://github.com/leonapivato/ai-assistant/issues/2593)).
- A policy ruling per call, a deny asking no question, no default approval, and the decision recorded and read back before invocation: **Built**, on [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) and [Permission decision](https://github.com/leonapivato/ai-assistant/wiki/Permission-decision). An authorisation is spent by the act it authorises: **Built**, [ADR-0192](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0192-an-authorisation-is-spent-by-the-act-it-authorises-and-the-trail-gains-an-invocation-row.md).
- Only the user's own input grants authority, a direct instruction's reach, one approval per part spent by its own effect, and approval of the end result: **Direction, not ratified** (owner, 2026-09-27); the one-approval-per-part spend rests on the built [ADR-0192](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0192-an-authorisation-is-spent-by-the-act-it-authorises-and-the-trail-gains-an-invocation-row.md). Outside content deciding whether but never what, where or to whom extends the built [Outside-content lineage](https://github.com/leonapivato/ai-assistant/wiki/Outside-content-lineage) rule "Outside content can never change a call's destination".
- The direction would supersede, once ratified: built approval binding to one exact call ([ADR-0148](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0148-an-egress-call-is-authorised-as-one-whole-and-nothing-in-it-moves-after-the-ruling.md)) and the [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) page's "the answer path resumes the recorded call"; [ADR-0244](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0244-a-confirm-on-a-search-parks-as-a-durable-question-and-the-answer-runs-that-exact-read-once.md)'s parked question as its own record, since the question lives in its story.

</details>
