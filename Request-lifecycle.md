[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → **Request lifecycle**

**How do the parts of the system cooperate to turn a request into an outcome?**

A request starts at a client spoke, is coordinated by the hub, and ends with an answer or an account of what happened. The hub may need information, a user decision, or an external capability along the way. This page follows those handoffs; the internal reasoning loop belongs inside the hub.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJxtUr1uAjEMfhUr8_ECNyCh63AdOrSoEkMXk5g24i5OHQeEEO_epFfUwtVTFPv7s3w2lh2Z1iT6zBQsPXh8FxzfApSKKOqtjxgUOsAE3eCpvFPkPc1H-jrS5-28s6mdNWexBCyAVj0HsBhx6wevpwnRLZbLvoXXRAJS_SSdGhwVnlgIfNixjPiNrjyQ66wj61P98gkCkSM3wWr1i0LatfBc2a6wGIUPONyKzB2UmCH95KTgfr2sIJKMXpXcnxD_yy-XmxbWlmOZneltFpPg412uaT-c1fJ4b6CfIC9kWRzoBxXagQ51zTeAa_JVSEeSpubJgzaVXwhT4T-y7CEpx-LNNGYsmdA7055NYR3rVTjaYQGZS2MwK69PwZpWJVNjcnSo13OZPi9ff_LDVg)

```mermaid
sequenceDiagram
    participant C as Client spoke
    participant H as Hub
    participant X as Source or action capability
    C->>H: User request
    opt More information or a user decision is needed
        H-->>C: Question or approval request
        C->>H: User response
    end
    opt A permitted capability is needed
        H->>X: Scoped request
        X-->>H: Information or action outcome
    end
    H->>H: Record the relevant outcome
    H-->>C: Answer, result, or reason work stopped
```

Read downward for an illustrative pass. The optional exchanges can happen at different points or more than once as the work becomes clearer. This is a map of handoffs, not a fixed ordering of permission checks. Every capability use must satisfy its applicable access, disclosure, and action rules before it happens.

## How it works

**The client carries the user's intent.** It sends the request and presents questions and results. The hub brings the conversation and relevant shared context to the work.

**The hub resolves what it needs.** Missing information may come from the user or a permitted source. A permission decision may allow an operation, require approval, or refuse it. Asking what the user means and asking whether an operation is authorized are different exchanges, even when both appear in the same interface.

**A capability returns evidence of what happened.** It may provide information, complete an action, or report a failure. A capability can be accessed through the hub's integrations or through an appropriate spoke; it is not necessarily another device. The hub uses the outcome to determine what to tell the user and which records to retain.

**The request reaches an honest stopping point.** That may be a completed answer, confirmed action, a request waiting for the user, or an explanation that work could not finish. Sending a command alone does not establish success, and an uncertain outcome should remain visible rather than being reported as complete.

## Example

From your phone, you ask the assistant to lower the living-room temperature. If the desired setting is unclear, the hub asks through the client. If the change needs approval, the client presents that choice.

Once the change is sufficiently specified and authorized, the hub coordinates the thermostat action. Its reported outcome determines the response: confirmation of the change, a failure, or an explanation that the result is uncertain. The client displays that account; the hub retains the relevant record.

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
