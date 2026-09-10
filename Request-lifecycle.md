[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → **Request lifecycle**

**How do the parts of the system cooperate to turn a request into an outcome?**

A request starts at a client spoke, is coordinated by the hub, and ends with an answer or an account of what happened. The hub may need information, a user decision, or an external capability along the way. This page follows those handoffs; the internal reasoning loop belongs inside the hub.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJxtkr1uAjEMx1_Fyny8wA0nITpchw4tqsTAYhIDEbk4dRwQQrx7FR1HocJTFP9t__xxMZYdmdZk-ikULb153AkOa1lHAICEot76hFFhAZhhETxFhZz4QK9EfRX1ZfPKt6q-JRexBCyAVj1HsJhw44PX8xSzmHVd38J3JgGpXFknV2BOMM8QiRw5OO19IDixHMBiBMtRfSw0aqtxUvjwOfu4A0eKPuRaumb1Qg4wJeEjhr-Iav1s1nWLFj5r6cpYaW_KO9FTxDNyThzzAwVF94w0h0QyeFVyD_2Dnxr7j9N1qxaWlhO51_VXsxHgPW5ZBrxDjyPmopaHV0D1cRttP2b4IsviQPcEQoGOdXFT_F05jmce84mkqQ2XoM04WMwcx41k5ZTImcYMJAN6Z9qL0T0N9d4cbbEENdfGYFFenqM1rUqhxpTkUKdDHD-vv7gT3Ac)

```mermaid
sequenceDiagram
    participant C as Client spoke
    participant H as Hub
    participant X as Source or action capability
    C->>H: User request
    loop As needed while work can continue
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

Read downward. The loop shows that resolving one request may take several questions, several capability calls, or a mixture of both. `opt` means an exchange is optional: a pass may use either exchange or both. A capability result may prompt a question or another scoped request on the next pass. A request that needs neither can proceed directly to an answer.

The diagram shows handoffs, not a fixed ordering of permission checks. Every capability use must satisfy its applicable access, disclosure, and action rules before it happens.

## How it works

**The client carries the user's intent.** It sends the request and presents questions and results. The hub brings the conversation and relevant shared context to the work.

**The hub resolves what it needs.** Missing information may come from the user or a permitted source. A permission decision may allow an operation, require approval, or refuse it. Asking what the user means and asking whether an operation is authorized are different exchanges, even when both appear in the same interface.

The hub's planner coordinates this repeated work: it uses each response or outcome to decide what is needed next and when to stop. This page shows the resulting exchanges across the hub's boundary; how the planner selects and revises its steps is a deeper question inside the hub. Repetition does not mean retrying indefinitely: work may pause for the user or stop without completing the requested action.

**A capability returns evidence of what happened.** It may provide information, complete an action, or report a failure. A capability can be accessed through the hub's integrations or through an appropriate spoke; it is not necessarily another device. The hub uses the outcome to determine what to tell the user and which records to retain.

**The request reaches an honest stopping point.** That may be a completed answer, confirmed action, a request waiting for the user, or an explanation that work could not finish. Sending a command alone does not establish success, and an uncertain outcome should remain visible rather than being reported as complete.

## Example

From your phone, you ask: “There's a great meteor shower tonight. Find somewhere nearby with clear skies and help me plan an outing.” The hub gathers forecast and viewing-location information through permitted capabilities. If it does not know how far you want to travel, it asks through the client. Your answer may lead to more searches before it presents a suitable plan; the forecast supports a recommendation, not a guarantee of clear skies.

You then ask it to reserve a campsite at the chosen location. The hub resolves any missing booking details and obtains approval if required before making the reservation. Checking availability may reveal that the site is full, prompting another choice and another scoped request. Planning the outing alone does not authorize a booking.

The final account separates the plan from the reservation's outcome. A confirmed booking can be reported as booked; a rejected booking leaves you with a plan but no reservation. If the booking request was sent but its outcome cannot be confirmed, the hub reports that uncertainty. The client displays that account, and the hub retains the relevant record.

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) | Who coordinates the work and keeps its state. |
| [Spokes](https://github.com/leonapivato/ai-assistant/wiki/Spokes) | How interfaces and devices carry requests, observations, and outcomes. |

<details>
<summary>Sources and verification</summary>

Design informed by client, coordination, and authorization boundaries inspected at [34b3f9e9](https://github.com/leonapivato/ai-assistant/commit/34b3f9e9cc9aec6af051e13fb0ce06bd1c3f2e63), on 2026-09-09. The walkthrough describes the intended interaction across those boundaries. It does not prescribe an internal iteration budget, recovery algorithm, or thermostat integration.

- [Coordination engine](https://github.com/leonapivato/ai-assistant/blob/34b3f9e9cc9aec6af051e13fb0ce06bd1c3f2e63/src/ai_assistant/orchestration/engine.py) and [component wiring](https://github.com/leonapivato/ai-assistant/blob/34b3f9e9cc9aec6af051e13fb0ce06bd1c3f2e63/src/ai_assistant/app/composition.py).
- [ADR-0084: client API](https://github.com/leonapivato/ai-assistant/blob/34b3f9e9cc9aec6af051e13fb0ce06bd1c3f2e63/docs/adr/0084-the-local-api-and-the-cli-as-a-client.md), including amendment records.
- [ADR-0017: disclosure boundaries](https://github.com/leonapivato/ai-assistant/blob/34b3f9e9cc9aec6af051e13fb0ce06bd1c3f2e63/docs/adr/0017-egress-boundaries.md) and [ADR-0148: authorization of a complete call](https://github.com/leonapivato/ai-assistant/blob/34b3f9e9cc9aec6af051e13fb0ce06bd1c3f2e63/docs/adr/0148-an-egress-call-is-authorised-as-one-whole-and-nothing-in-it-moves-after-the-ruling.md).

</details>
