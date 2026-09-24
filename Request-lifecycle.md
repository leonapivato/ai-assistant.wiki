[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → **Request lifecycle**

**How do the parts of the system cooperate to turn a request into an outcome?**

A request starts at a client spoke, is coordinated by the hub, and ends with an answer or an account of what happened. The hub may need information, a user decision, or an external capability along the way. This page follows those handoffs; the internal reasoning loop belongs inside the hub.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJxtksFuwjAMhl_Fyrl9gR4qoe7QHXbY0CQOXExiIFobZ44DQoh3n6JSGIicovj_7S9_cjaWHZnGJPrNFCy9edwJjmtZBwCAiKLe-ohBoQNM0A2egkKK_EOvRH0R9XnzqrYqtSVnsQQsgFY9B7AYceMHr6fZ09Vt2zfwnUhAClfSuTQwR1hY4ZRAs4RUlZ6ByJEDDA4iyehVyU36sjgqfPiUfNiBI0U_pDK-dPZSbDEKH3C4O8rq67ptuwY-y_jCWYivyhvVg-MRO0UOie4KCk9IizvrvwzAz9d5xmnbVQNLy5Hc6_mregJ4D1uWEW_QU8yc1fL4CqhsrvH2U4cvsiwOdE8gNNChPN7svymneBYhHUmqcuE8aDUFi4kDHFl-ICnHSM5UZiQZ0TvTnI3uaSx_ztEW86DmUhnMystTsKZRyVSZHB3q_Bmnw8sfpH_diA)

```mermaid
sequenceDiagram
    participant C as Client spoke
    participant H as Hub
    participant X as Source or action capability
    C->>H: User request
    loop Across turns, as needed and permitted
        opt Missing details or required approval
            H-->>C: Question or approval request
            C->>H: User response
        end
        opt A permitted capability is needed
            H->>X: Scoped request
            X-->>H: Information or action outcome
        end
    end
    H->>H: Record the relevant outcome
    H-->>C: Answer, result, or reason work stopped
```

Read downward. The loop follows work across a conversation, which may span several turns. Resolving a request may take several questions, several capability calls, or a mixture of both. `opt` means an exchange is optional: a pass may use either exchange or both. A result may inform a later question or scoped request. A request that needs neither can proceed directly to an answer. The loop does not prescribe how many planning or execution steps run within one turn.

The diagram shows handoffs, not a fixed ordering of permission checks. Every capability use must satisfy its applicable access, disclosure, and action rules before it happens.

## How it works

**The client carries the user's intent.** It sends the request and presents questions and results. The hub brings the conversation and relevant shared context to the work.

**The hub resolves what it needs.** Missing information may come from the user or a permitted source. A permission decision may allow an operation, require approval, or refuse it. Asking what the user means and asking whether an operation is authorized are different exchanges, even when both appear in the same interface.

Inside the hub, the planner proposes a plan and may request more information. The hub's orchestration coordinates that work and enforces permission decisions and stopping limits; the planner does not authorize or execute its own proposals. [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) explains how advertised capabilities and evidence shape the proposal; [Execution](https://github.com/leonapivato/ai-assistant/wiki/Execution) explains how the hub handles that plan and reports the outcome.

**A capability returns evidence of what happened.** It may provide information, complete an action, or report a failure. A capability can be accessed through the hub's integrations or through an appropriate spoke; it is not necessarily another device. The hub uses the outcome to determine what to tell the user and which records to retain.

**The request reaches an honest stopping point.** That may be a completed answer, confirmed action, a request waiting for the user, or an explanation that work could not finish. Sending a command alone does not establish success, and an uncertain outcome should remain visible rather than being reported as complete.

For an action, the client shows the recorded execution result alongside the assistant's explanation. The explanation does not replace that record: if the prose claims success but the recorded result says otherwise, the prose is wrong.

## Example

From your phone, you ask: “There's a great meteor shower tonight. Find somewhere nearby with clear skies and help me plan an outing.” The hub gathers forecast and viewing-location information through permitted capabilities. If it does not know how far you want to travel, it asks through the client. Your answer may lead to more searches before it presents a suitable plan; the forecast supports a recommendation, not a guarantee of clear skies.

You then ask it to reserve a campsite at the chosen location. The hub resolves any missing booking details and obtains approval if required before making the reservation. Checking availability may reveal that the site is full, prompting another choice and another scoped request. Planning the outing alone does not authorize a booking.

The final account separates the plan from the reservation's outcome. A confirmed booking can be reported as booked; a rejected booking leaves you with a plan but no reservation. If the booking request was sent but its outcome cannot be confirmed, the hub reports that uncertainty. The client displays that account, and the hub retains the relevant record.

## Explore deeper

| Page | What you’ll understand |
| --- | --- |
| [Task lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Task-lifecycle) | The six responsibilities that carry a retained goal from understanding through verification. |

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) | Who coordinates the work and keeps its state. |
| [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) | How available capabilities and evidence shape the hub's proposal. |
| [Execution](https://github.com/leonapivato/ai-assistant/wiki/Execution) | How the hub carries out permitted work and reports what happened. |
| [Sensors](https://github.com/leonapivato/ai-assistant/wiki/Sensors) | How a request and everything else the hub senses come in. |
| [Actuators](https://github.com/leonapivato/ai-assistant/wiki/Actuators) | How the outcome and any actions go back out. |

<details>
<summary>Sources and verification</summary>

The Planning and Execution links and division of responsibility were rechecked at [4e150836](https://github.com/leonapivato/ai-assistant/commit/4e150836f0a3b95352d36ce98bd41b123aecfef9), on 2026-09-10, against ADR-0211, ADR-0176 §6, and the orchestration loop and engine. The broader source review below retains its inspected revision.

Implementation inspected at [b9bac0a7](https://github.com/leonapivato/ai-assistant/commit/b9bac0a79c34dd43609cab087e3e5053ea6fd295), on 2026-09-10.

The diagram describes handoffs across a conversation, not a single autonomous execution loop. ADR-0228 §§2–4 limits planning within a turn to two planner calls and an operation-specific budget; ADR-0240 §6 changes the empty-read revision condition without raising that bound. These limits are enforced by orchestration, not chosen by the planner. The adopted dependent-workflow requirements are tracked in [#2171](https://github.com/leonapivato/ai-assistant/issues/2171), with recovery in [#2172](https://github.com/leonapivato/ai-assistant/issues/2172). The outing is an illustrative user experience, not a specification of a booking integration or recovery algorithm.

ADR-0170 §§5–6 requires the execution account beside the composed reply and makes the record authoritative when they disagree. ADR-0014 §4 preserves indeterminate outcomes rather than guessing or automatically retrying them. A planner read request is not an action step: ADR-0231 §9 requires recorded authorization for web search, but its servicer does not ask or park the user. Its later supersessions distinguish establishing authorization from resuming a search and require an explanation when a search was not serviced.

- [ADR-0014: plans, deterministic execution state, and uncertainty](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0014-planning-model.md) and [ADR-0228: bounded plan revision](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0228-a-serviced-read-may-revise-the-plan-once-and-the-turn-stops-looking-at-a-bound-or-a-deadline.md), including [ADR-0240: empty structured reads](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0240-the-planner-asks-by-window-and-label-and-an-empty-structured-read-sends-it-back-to-plan.md).
- [ADR-0170: replies and the authoritative execution account](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0170-a-reply-is-not-a-tool-the-turn-composes-its-answer-and-the-outcome-carries-it.md), including its streaming and routed-outcome supersessions.
- [ADR-0084: client API](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0084-the-local-api-and-the-cli-as-a-client.md), including its amendment and supersession records.
- [ADR-0017: disclosure boundaries](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0017-egress-boundaries.md) and [ADR-0148: whole-call authorization](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0148-an-egress-call-is-authorised-as-one-whole-and-nothing-in-it-moves-after-the-ruling.md), including their recorded supersessions.
- [ADR-0231: web-search authorization and servicing](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0231-the-planner-asks-for-a-search-the-turns-own-words-compose-it-and-the-results-come-back-as-records.md), read with its supersessions in [ADR-0235](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0235-the-establishing-act-rides-an-answer-to-a-confirmation-live-or-recorded-and-a-refused-search-reaches-the-user-as-history-and-not-as-work.md), [ADR-0238](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0238-a-destination-the-user-chose-may-be-told-what-the-turn-knows-and-the-searching-that-follows-runs-under-a-per-conversation-budget.md), [ADR-0241](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0241-the-search-seam-is-handed-the-deadline-it-runs-under-and-an-expiry-is-an-outcome-of-its-own.md), [ADR-0242](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/docs/adr/0242-the-act-that-trusts-a-destination-has-its-own-surface-and-a-search-that-did-not-happen-is-explained-in-the-reply.md).
- [Planner](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/src/ai_assistant/planning/planner.py), [orchestration loop](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/src/ai_assistant/orchestration/loop.py), [step runner](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/src/ai_assistant/orchestration/runner.py), and [engine](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/src/ai_assistant/orchestration/engine.py).
- [Search servicing](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/src/ai_assistant/orchestration/reads.py), [reply composition](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/src/ai_assistant/orchestration/composing.py), and [client rendering](https://github.com/leonapivato/ai-assistant/blob/b9bac0a79c34dd43609cab087e3e5053ea6fd295/src/ai_assistant/interfaces/cli.py).

</details>
