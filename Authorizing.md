[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → **Authorizing**

## How does the assistant decide whether an action may run?

**Authorizing** is the phase that checks each action a plan proposes against the authority the user has given, before anything runs. It decides by rule, with no model call: an action the user's authority covers goes on to [acting](https://github.com/leonapivato/ai-assistant/wiki/Acting); one that needs the user's say sends processing back to [planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) to ask; one that policy forbids does not run. Like a human who checks what they were actually asked to do before spending someone else's money, it looks at what was agreed, not at how convincing the plan sounds.

```mermaid
flowchart LR
    P["A plan's actions"] --> Z["Authorizing<br/>by rule, no model"]
    S["The user's stored approvals<br/>found through the story"] --> Z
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

**Only the user's own input grants authority,** and judgment can always take it away but never add it. Input can carry the user's authority only when its author is established as the user and it was sent as an instruction, which each kind of [channel](https://github.com/leonapivato/ai-assistant/wiki/Channels) declares: a message in a conversation can, while a reminder the user set, an overheard remark or a forwarded email cannot. Whether such a message actually instructs something, and what, is part of the meaning [understanding](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation) records.

| The user… | What it authorizes |
| --- | --- |
| Gives a direct instruction | The action it names, with the values the user stated or that are obvious from context. Anything material planning had to choose is asked about first. |
| Says yes to a question | One approval for each part the question showed, each spent by its own effect. Limits shared across parts, such as a total budget, are checked across the group. |

**Approval covers the end result, not each step.** The question is generated from its parts and limits, so what the user saw is what gets checked. Inside those limits, planning chooses the steps freely. An effect that is not one of the parts shown needs a new approval.

**Outside content decides whether, never what, where or to whom.** A condition the user set can be checked against outside content, such as a forecast. The destination, recipient and amounts come from the user. Outside content may suggest them, but only as a question that shows them plainly.

**An approval is stored when the user gives it.** Understanding reads the answer or instruction once, as flexibly as language needs: a yes to only one part, a lower limit, a condition such as "if it's still sunny". What is stored is what the user approved, with any narrowing and condition, and what the question showed. An answer that is unclear approves nothing, and the assistant asks again. Authorizing finds the stored approvals through the activation's [story](https://github.com/leonapivato/ai-assistant/wiki/Stories) and never works out afresh what the user meant.

**At the moment of acting,** a condition is checked against fresh facts: by rule where it is a value, such as a price limit, and by a fresh model judgment, citing what it read, where it needs one, such as whether the forecast is dry. Authorizing confirms that judgment by rule before the action runs. Judgment here can only find an exact match, or stop and ask: "close enough" counts as different, and a condition that is not clearly met is not met. When the approved thing turns out to be impossible, or has changed, nothing runs; planning reports it and offers any alternative as a new question.

**Approvals end.** Each is spent by its own effect, expires after a while, and lasts at least until any time it names, such as "book it Friday at 8". A later message may withdraw or narrow an approval, by understanding's judgment, but never widen it.

**A timer grants nothing.** An activation a timer starts acts only on approvals the user already gave; the timer decides when, never whether.

## What it checks

| Check | What it asks |
| --- | --- |
| **The user's authority** | Does a direct instruction or a stored approval, found through the activation's [story](https://github.com/leonapivato/ai-assistant/wiki/Stories), cover this action exactly, with its values, and is any condition met now? |
| **Policy** | Does the hub's policy allow this kind of action at all, and does it require the user to confirm? |
| **Where the values came from** | Did outside content choose what, where or to whom? If so, the action needs the user, with those values shown plainly ([Outside-content lineage](https://github.com/leonapivato/ai-assistant/wiki/Outside-content-lineage)). The round's own message is checked by its place alone. |

## Rules

- **By rule, never by judgment.** Models propose; authorizing decides. Nothing written inside the activation can talk it into allowing an action.
- **Checked again at the last moment.** The approval, and any condition, is rechecked after acting takes the lock on the thing acted on, so a cancel that arrived in the meantime still stops the action.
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

Checked against [31c793a3](https://github.com/leonapivato/ai-assistant/commit/31c793a3) on 2026-09-27; the 2026-10-05 changes against [8fe54b36](https://github.com/leonapivato/ai-assistant/commit/8fe54b36).

- **Direction, not ratified** (owner, 2026-10-05, the phases' pass 0), replacing approvals computed by rule from the story: an approval is stored when the user gives it, its meaning set once by understanding; conditions are checked fresh at the moment of acting, by rule or by a cited model judgment that authorizing confirms; judgment then only allows an exact match or stops and asks; impossible or changed means report and ask anew, never substitute; approvals expire, last at least until a time they name, and may be withdrawn or narrowed but never widened; a timer grants nothing.
- **Ratified, not built**, [ADR-0292](https://github.com/leonapivato/ai-assistant/blob/8fe54b36/docs/adr/0292-a-channel-is-the-spokes-facing-one-thing-and-the-assistants-edge-is-its-own.md) §5: input carries the user's authority only when its author is established as the user and the user sent it as an instruction; a reminder the user set authorizes nothing (§5:4); each kind declares how it establishes authors. [ADR-0293](https://github.com/leonapivato/ai-assistant/blob/8fe54b36/docs/adr/0293-the-hubs-chat-is-a-hosted-medium-and-a-conversation-keeps-its-own-transcript.md): a conversation message is the user's, established, sent as an instruction (§4); what an answer authorizes is authorizing's (§6); its options and an answer naming its question are set aside (owner, 2026-10-05: questions and answers are ordinary messages, which would supersede ADR-0293 §6's options and an answer naming its question; recorded when the phases' ADRs are written). Whether a message instructs, and what, being understanding's meaning: **Direction, not ratified** (owner, 2026-10-05).
- Until the authority milestone, the phases apply the built lineage rule: a call that leaves the hub, planned in an activation that has read outside content, needs the user, digested evidence and a marked story summary or note counting as outside content read; how a value's source is traced is the authority milestone's: **Direction, not ratified** (owner, 2026-10-11, on the phases' proposal [#2723](https://github.com/leonapivato/ai-assistant/pull/2723)). The rule is [ADR-0181](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/docs/adr/0181-an-egress-call-records-whether-it-was-planned-over-external-content.md) §5, with [ADR-0247](https://github.com/leonapivato/ai-assistant/blob/4a111465/docs/adr/0247-the-configured-web-search-provider-is-the-destination-the-owner-chose-and-the-recipient-they-granted-and-the-call-budget-is-removed.md)'s exception for a search at the configured provider.
- **Direction, not ratified** (owner, 2026-10-11, the passes over the ADRs [#2723](https://github.com/leonapivato/ai-assistant/pull/2723) converts into): every call goes through authorizing, the assistant's own records included, and remembering also through the memory policy; an activation has read outside content when its record says so (an outside trigger, digested evidence, a marked story summary or note); the round's own message is checked by its place alone, never by the outside-content rule.
- Authorizing as a controller phase, deciding by rule, the recheck after the lock, and outside content deciding whether but never what, where or to whom: **Direction, not ratified** (owner, 2026-09-27; [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller)). How approvals are stored and looked up, the question's parts and limits, how long an approval lasts ([#2589](https://github.com/leonapivato/ai-assistant/issues/2589)), and where tool selection sits are left to the phase's design ([#2593](https://github.com/leonapivato/ai-assistant/issues/2593)).
- A policy ruling per call, a deny asking no question, no default approval, and the decision recorded and read back before invocation: **Built**, on [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) and [Permission decision](https://github.com/leonapivato/ai-assistant/wiki/Permission-decision). An authorisation is spent by the act it authorises: **Built**, [ADR-0192](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0192-an-authorisation-is-spent-by-the-act-it-authorises-and-the-trail-gains-an-invocation-row.md).
- Only the user's own input grants authority, a direct instruction's reach, one approval per part spent by its own effect, and approval of the end result: **Direction, not ratified** (owner, 2026-09-27); the one-approval-per-part spend rests on the built [ADR-0192](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0192-an-authorisation-is-spent-by-the-act-it-authorises-and-the-trail-gains-an-invocation-row.md). Outside content deciding whether but never what, where or to whom extends the built [Outside-content lineage](https://github.com/leonapivato/ai-assistant/wiki/Outside-content-lineage) rule "Outside content can never change a call's destination".
- The direction would supersede, once ratified: built approval binding to one exact call ([ADR-0148](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0148-an-egress-call-is-authorised-as-one-whole-and-nothing-in-it-moves-after-the-ruling.md)) and the [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) page's "the answer path resumes the recorded call"; [ADR-0244](https://github.com/leonapivato/ai-assistant/blob/31c793a3/docs/adr/0244-a-confirm-on-a-search-parks-as-a-durable-question-and-the-answer-runs-that-exact-read-once.md)'s parked question as its own record, since the question lives in its story.

</details>
