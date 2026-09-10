[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → **Planning**

**How does the hub turn a request into a plan, gather missing information, and decide when to hand the plan to Execution?**

The planner proposes work from the request, available context, and capabilities advertised by the hub. Orchestration—the code coordinating the hub's work—services requests for evidence and decides whether another planning pass is allowed. The output is a **final plan for this turn**, with zero or more proposed steps.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJytVl1v2zYU_SsXzKs1o4mddMLQIZiTbUjROmmRZrP6cEVdWYQlkiMpO0aS_z6Q-orc7CWL30TxnnPuuR_yA-MqIxazvFQ7XqBx8HWRSACAP1cJu6F_arIOUGbAlXR07xL2HaLoA9w2t2ydrg3qApYfVwlbliilkOuEfW9e-99tAMIMMNuSccJSBhw1pqIUbg8SK7K_pGb6ITeqAlcQOKVKMLQW1pl9R7gcEJcdFRnQRmllyQKCLlEGIC9XaSeURI-DGZgmkQ7r-qGV1J5T9mvCngaCa3_r8S-yj3A-nPa5XviUfkdXkAHaiowkp1HK_nf-kLCvtZGgyVTCNSkGMZbMVnAh1550YLpZJexLeEWDriC_ia1lRgZQ61JwTEsCXhDf2B-Ib0KKV6uEXRHpXmDvTNCgasdVNVZNMhsergLKIhi1FVYo6TsgE95V22OVwqcGFp2wuTi0cdElFwNKFezSbYeARmsfuy4aLn9SkNcmXDUt7yNcrhJ2KXwxfTjkyoArhAVXm6bgf5NRoAxUyhBYR3rsynkLHcMmOHIvrAsaSvToh3X_pPrD3pLLYMfdKmG_KemErH2XwsU98do7Euiam7wUfAO3kLDCOW3j6XQtXFGnP3FVTUtSErXYolNTFBFaK6xD6aY7sRFT39PRmiQZ9KBHuwJd5AqKdNPskSFOYks2YZCwP9RumCNB1heWF2GA2vsJey5p-RaSvJoKdS8A2wHEElLyHdUN4pj7-jXcfkKjflgC5bcCHeBopqEilDasqELtQDgQth0xysYqzv-_ipEB3wqSPXEYVKhwDyn9B__NG_P7AvhyF3XaMdrD1TFWcPUGCkJXhlJHKfLND3XxHwoj0trRAfni1Q3YrYID99F1y_Xl_TKmv3wtveyz9qBkI6ciGia_k5KHDdV042hFjWXcvUZGv2hGDnzWJEMD9GogvGo_zW5fEiwhF2UZH2UpYU4T64zaUHx0PD89oXTCValMfPTu7Hg-nz0Pu-vCeM7prA97d4onM-zDZvOT42zE9rGJk0oOXKezs9n7tH2MdiJzRXys77uDDG2BxuA-nsP8OdjF7QtgP8_wJH3_YiybsIpMhSJj8QNzBVX-n01GOdalY08ThrVTX_aSs9iZmias1hk6WghcG6yaw6d_AVTpE9M)

```mermaid
flowchart TD
    I["Request and context"] --> V
    subgraph PL["Planning"]
        V["Read advertised capability names<br/>from the tool registry"] --> P
        P["Planner proposes a plan<br/>and optional read request"] --> Q{"Read requested?"}
        Q -->|Yes| A
        subgraph EV["Gather evidence"]
            A{"Turn permits<br/>read servicing?"} -->|Yes| R["Service requested reads<br/>under applicable checks"]
            R --> K["Keep evidence<br/>and read outcome"]
        end
        K --> D{"Revision conditions<br/>and limits satisfied?"}
        D -->|Yes: another planning pass| V
        D -->|No further revision| F["Final plan for this turn<br/>Zero or more steps"]
        A -->|No: keep existing plan| F
        Q -->|No| F
    end
    F --> X["Continue to Execution"]

    click V "https://github.com/leonapivato/ai-assistant/wiki/Plan-generation#what-the-planner-receives" "How capabilities reach the planner"
    click P "https://github.com/leonapivato/ai-assistant/wiki/Plan-generation#the-map" "How a proposal becomes a plan"
    click Q "https://github.com/leonapivato/ai-assistant/wiki/Read-servicing" "What a read request means and how it is serviced"
    click A "https://github.com/leonapivato/ai-assistant/wiki/Read-servicing#the-map" "When and how reads may be serviced"
    click R "https://github.com/leonapivato/ai-assistant/wiki/Read-servicing#the-map" "How the hub services requested reads"
    click K "https://github.com/leonapivato/ai-assistant/wiki/Read-servicing#what-comes-back" "What a read contributes"
    click D "https://github.com/leonapivato/ai-assistant/wiki/Plan-revision#the-map" "What permits another planning pass"
    click F "https://github.com/leonapivato/ai-assistant/wiki/Planning#what-passes-to-execution" "What final means for this turn"
    click X "https://github.com/leonapivato/ai-assistant/wiki/Execution#the-map" "Open the execution map"
    style P fill:#dbeafe,stroke:#2563eb,color:#172554
    style X fill:#dcfce7,stroke:#16a34a,color:#14532d
    style PL fill:none,stroke:#64748b,stroke-width:2px,stroke-dasharray:5 5
    style EV fill:none,stroke:#94a3b8,stroke-dasharray:5 5
```

Read downward. The return arrow makes another planning pass with the accumulated evidence and refreshed capability names. The dotted boxes group work inside the hub. Select a node to open its explanation.

## Reading the map

**Supply capabilities, then generate a proposal.** The hub gives the planner the capability names from the same registry Execution uses. A proposal names capabilities and parameters; it can also request evidence. [Plan generation](https://github.com/leonapivato/ai-assistant/wiki/Plan-generation) explains the inputs, model response, and conversion into a plan.

### Read requested?

This decision checks whether the plan carries a usable read request. A proposal can contain both steps and reads; requesting evidence does not discard the steps. If there is no read request, the current plan goes straight to the handoff.

**Service the requested evidence.** The turn must permit read servicing, and each requested source has its own checks. The hub keeps the resulting evidence and read outcome. [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) explains refusals, failures, and what can be added to the context.

**Decide whether to revise.** This decision happens **after servicing**. New evidence can support another planning pass when the operation and its limits allow one; the governing rule permits at most one revision per turn. [Plan revision](https://github.com/leonapivato/ai-assistant/wiki/Plan-revision) explains the conditions and stopping paths.

A clarification answered by the user becomes context for a later conversational turn. That exchange belongs to [Request lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle); it is separate from the read-servicing loop shown here.

## What passes to Execution?

The final plan is the proposal being used for this turn. It may be the first plan or its revision, and it can still be incomplete. Evidence gathered after the last planning call remains available for the reply, even though the plan has not incorporated it.

**Continue to [Execution → the map](https://github.com/leonapivato/ai-assistant/wiki/Execution#the-map).** Execution handles the proposed steps through tool selection, argument validation, and permission checks. A plan with no steps proceeds to a reply without starting an execution. The handoff does not establish approval or success.

## Example

> Reserve the campsite we used last summer for September 19–20, 2026, for two people.

Assume a booking capability is advertised. The first proposal supplies the dates and party size and asks for the previous campsite. A permitted memory read supplies its identifier. If a revision is allowed, the new plan includes that identifier and reaches Execution.

If revision is unavailable, the first plan remains in use. Under a booking contract that requires the identifier, Execution must reject the incomplete arguments. Finding the previous campsite also establishes nothing about availability for the new dates.

The [worked artifacts](https://github.com/leonapivato/ai-assistant/wiki/Plan-generation#example) show the first response, returned evidence, and final plan.

## Explore deeper

| Page | What you’ll understand |
| --- | --- |
| [Plan generation](https://github.com/leonapivato/ai-assistant/wiki/Plan-generation) | How inputs become a structured proposal, with worked JSON artifacts. |
| [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) | Which reads may run and what evidence and outcomes return. |
| [Plan revision](https://github.com/leonapivato/ai-assistant/wiki/Plan-revision) | When evidence triggers another pass, and what stops revision. |

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Execution](https://github.com/leonapivato/ai-assistant/wiki/Execution) | How the hub handles the final plan and reports outcomes. |
| [Request lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle) | How requests, clarification, and answers cross between the user, client, and hub. |

<details>
<summary>Sources and verification</summary>

Implementation and governing clauses inspected at [4e150836](https://github.com/leonapivato/ai-assistant/commit/4e150836f0a3b95352d36ce98bd41b123aecfef9), on 2026-09-10. This is a source review, not an end-to-end workflow test.

- **Proposal:** [ADR-0211](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0211-the-planner-is-told-which-capabilities-exist-and-an-act-nothing-advertises-is-declined.md) §§1, 3–7 and [ADR-0226](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0226-the-planner-names-one-more-read-beside-its-plan-and-the-loop-services-it-into-the-supply.md) §§4–5, checked against [planner conversion](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/planning/planner.py) and [LearningLoop.respond and _planned](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/loop.py). Capability names inform proposals; they grant no permission.
- **Servicing and revision:** [ADR-0228](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0228-a-serviced-read-may-revise-the-plan-once-and-the-turn-stops-looking-at-a-bound-or-a-deadline.md) §§2–5 and [ADR-0240](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0240-the-planner-asks-by-window-and-label-and-an-empty-structured-read-sends-it-back-to-plan.md) §§5–7, with [ADR-0242](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0242-the-act-that-trusts-a-destination-has-its-own-surface-and-a-search-that-did-not-happen-is-explained-in-the-reply.md)'s reporting amendment. The map separates the turn's audience gate from checks within servicing. Its revision branch groups conjunctive conditions; it does not prescribe their diagnostic order. Detailed evidence is retained on Read servicing and Plan revision.
- **Handoff:** [ADR-0170](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0170-a-reply-is-not-a-tool-the-turn-composes-its-answer-and-the-outcome-carries-it.md) §§5–6, [ADR-0176](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0176-a-planner-may-decline-to-name-a-capability-and-the-decline-is-asserted-rather-than-empty.md) §6, and [ADR-0145](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0145-arguments-are-checked-before-anyone-is-asked-and-one-dialect-is-read.md) §§1, 4, checked against [engine](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/engine.py) and [step runner](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/runner.py). Zero steps starts no execution. Missing required arguments prevent a call. The campsite capability and contract are illustrative.
- **Scope:** The map follows the path where plan generation succeeds; generation errors are shown on its child page. Replanning after an execution result remains a separate design question in [#2202](https://github.com/leonapivato/ai-assistant/issues/2202).

</details>
