**What is this system, and where does each part of it live?**

The hub is the assistant itself. Spokes are how it meets the world: sensors give it input, actuators carry its output, and a client does both, so it is the surface a person uses.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eNpVkk9v4jAQxb-KZQ57CRvIH0BRVYmm1faAelh2T5s9OPaYWDhxZI-LUNXvvg4pWfBpPHq_ec8af1BuBNCCSm1OvGEWye5n1ZFwnK8PlvUNeXn-8fKnovveHMGRyieLZUYacyLYAGHOKYesQ9ICoLv0TsZqUdG_45zhCGWBozId-fX0v7t_G8ZC54x1D7WNHw_qHYhCorre492AchekpVbQ4SitDTbFxa0H60z3zYXAVjIOd9y2DNyWo2d4NeHM2nNwccR4vPWBTozF6--nQL36-qK_f2XgQMuJ2b-R-fxxIMZ7uSMPd41QXBTbcrxzrfhxkFW0QexdEccHhY2vv3PTxhpMx3r1HtLGTM0n2_ikjioeN1DRr_3gWcNlvlRaFzNRA5MQObRBVcySfJVCHXGjjS1my3WS59ktGJKPnBQykZuJE3WyXq-v3CZdbrL0lgvRv7hcplJO3JqnDMSVS2C5WOW33La8covgmE3ccsXSjE05szxNwhpoRFuwLVOCFh80rKAdPqkAybxG-hlR5tHszx2nBVoPEfW9YAjPioU_247Nz38tM-j9)

```mermaid
flowchart LR
    subgraph EDGE["Spokes — how the assistant meets the world"]
        direction TB
        SN["Sensors<br/>give it input"]
        CL["Clients<br/>both: the person's surface"]
        AC["Actuators<br/>carry its output"]
    end
    HUB["Hub<br/>the assistant itself"]
    SN --> HUB
    CL <--> HUB
    HUB --> AC
    click CL "https://github.com/leonapivato/ai-assistant/wiki/Spokes"
    style HUB fill:#dbeafe,stroke:#2563eb,color:#172554
    style SN fill:#fdf2f8,stroke:#db2777,color:#831843
    style CL fill:#f5f3ff,stroke:#7c3aed,color:#2e1065
    style AC fill:#f0fdf4,stroke:#16a34a,color:#14532d
```

Arrows point the way information moves. A linked box has a page.

## Where to read

| Branch | What you'll understand |
| --- | --- |
| [Spokes](https://github.com/leonapivato/ai-assistant/wiki/Spokes) | What connects to the hub, and what stays at the edge. |
| [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) | What the hub owns, and how it keeps working between interactions. |
| [Request lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle) | One request from a spoke through the hub and back, including questions and approvals. |
| [Task lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Task-lifecycle) | The six responsibilities a turn carries a goal through, and the retained goal they share. |
| [Understanding the request](https://github.com/leonapivato/ai-assistant/wiki/Understanding-the-request) | The understanding stage, goal association and the recorded interpretation. |
| [Investigating the request](https://github.com/leonapivato/ai-assistant/wiki/Investigating-the-request) | The planner-and-read loop: read kinds, rounds, evidence and stopping rules. |
| [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) | How a proposal is generated from its inputs, and the definitions behind each input. |
| [Execution](https://github.com/leonapivato/ai-assistant/wiki/Execution) | Tool selection, permission and approval, execution and the reply's account. |

## Reading the pages

**Process pages** explain how work proceeds and carry one map at one level of detail. **Definition pages** explain what a term means, with an example. Each page names the application revision it was last checked against in its collapsed **Sources and verification** section; a page checked against an older revision may describe behavior that has since changed, and pages are rechecked when next needed rather than on a schedule.

<details>
<summary>About this wiki</summary>

This wiki explains the implemented system and nothing else. Proposals and design under discussion are draft pull requests under `docs/proposals/` in the application repository and become ADRs when accepted; they do not get wiki pages.

| Source | What it establishes |
| --- | --- |
| This wiki | Maintained explanations and diagrams of the implemented system. |
| [Architecture decision records (ADRs)](https://github.com/leonapivato/ai-assistant/tree/main/docs/adr) | Architectural decisions, constraints, and rationale, including amendments. |
| [Code and tests](https://github.com/leonapivato/ai-assistant) | The implementation at the revision identified on a page. |
| [Issues](https://github.com/leonapivato/ai-assistant/issues) and [GitHub Milestones](https://github.com/leonapivato/ai-assistant/milestones) | Issues hold development work, unresolved decisions and evidence; native milestones hold agreed delivery scope and acceptance status. |
| [User guides](https://github.com/leonapivato/ai-assistant/tree/main/docs/guide) | Installation and operating instructions. |

The wiki links to ADRs; ADRs remain self-contained and do not depend on wiki content. Revising a wiki page does not amend an ADR.

Maintainers: use the [page template](https://github.com/leonapivato/ai-assistant/wiki/Page-template) for concept pages and the [maintainer guide](https://github.com/leonapivato/ai-assistant/wiki/Maintaining-the-wiki) for navigation rules, source authority and publishing.

</details>
