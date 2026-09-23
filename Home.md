**What is this system, and where does each part of it live?**

[ai-assistant](https://github.com/leonapivato/ai-assistant) is a personal assistant built around interchangeable language models, long-term memory and tools. One **hub** runs as a resident process and owns everything durable; **spokes** connect people and devices to it. This page is the map of the system as the code on `main` implements it. Every page below branches from a box here.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eNrFVm1v2kgQ_isr5yscgUBDUVSpXKok0l2KMHmpSj8s6zFeZb3r211DadX89s6sa2MiRWqjqucPYGae2Zln3pavkTAJRJMoVWYrMm49W0yXmuHjytXa8iJj8ezjMooL8wBuGX2qlPQk0oLw0mj2z3wvnSJ4as3WgT1b2d4bD5894zphGyMFHBywQOjfJs9Jq6TeK0EnT2K4vKFzL8sVW5aD4_6QGQ3MgpMJaM8KawQ4xwqwLOGe_wjN2N0zAdccD3zMrmbv0Mlb5kurDwyfZ0vPWzJC1YaTGg1Zt_uG3aD0RidgnUd-tfSCsM4ZIbmHkJ-14arWXqH2Sm_Aebmu9ZScQvHm3FvE3HIlkSdQXitQ6TNj5ReoUfeIevcZROkb0QcyBCvTXS2Zo2QOhTrMUpP8g-RMKfIp-C2ADglyv5Ch634gtkZizJnSYrFC2IIr9MZth0HOZUjD4-Mjux4g_P0KO2izpyiMdqai3eBOEHdtPFIKEHSPIGwJPLAshMmlXjfYITUxRl80JxalXcNPUI-pT2PsJvgVzjFx_hfyqglDDPEgNDwW2LrQK66pMBTS4SC6BkrULrA1XCdUv4XcUM-LJgkxEZuBzaVzFIe3mMmATkBIEuERSER7_Pa2dL6xHFEzWpHJzb7V0Fw84XmQFRoSbJ4uNkRr5i-CKF48Gd-7cypk6akmzGdQD-qE5UhW0U9iYzEyBxwjCYsixUwL7nxb7Y1R-6jiGTujBsatUAnwpZLcnVcCoaR4YFO2jDLvCzfp9dbSZ-XqL-yKngKjeUHzanpcdjkmjobU97byQfbqTYe2dxnH3cUcSZh0IbrMbJn0DDtNY-UR13a4-NMOb17icL-WcEC6WJeuhf9KoM7A4xZYp7KNYPiyDoPIaFkx_mN_hWXXDubi9wdzieR52DcslTpxmAnHqpXZ9nz1Es_7TftcGmjyNNguBoc6jreUMcWh59uXeK42c8gfa7Y5_uzQDVYPchj2PbDt9P7_cDp_idN5ldGukimInVDQVJXWgaXLBz-5yMAFCbrCC7127PxOQbVyUqnU5ChZAU-h47zFAZkcDUavTmDVEUYZOznqnw5Go2HbEvdSZZf201H6urF7NTwdjhu74xQtedsuXtR2kAoYN3aCj_nxsLY77Z-k_UHb7u68thunPBWN3eshP1mNn_qLOlGOmecyiSZfI2Sf0x-xBFJeKh9960R4q5t4p0U0wb0Nnags6PY7lxzXeV4Jv30HH_Q4nQ)

```mermaid
flowchart TB
    subgraph SP["Spokes"]
        direction LR
        B["Browser<br/>text and voice"]
        T["Command line"]
    end
    subgraph HUB["Hub — one resident process per data directory"]
        direction TB
        subgraph PIPE["A turn"]
            direction LR
            A["Activation"] --> U["Understand"] --> G["Associate<br/>goal"] --> I["Investigate<br/>and plan"] --> V["Validate and<br/>authorize"] --> X["Execute"] --> Y["Verify"] --> R["Reply"]
        end
        subgraph BG["Between turns"]
            direction LR
            N1["Ingest sources<br/>calendar, email"] ~~~ N2["Observe and<br/>consolidate"] ~~~ N3["Notify<br/>reconsider, upcoming"] ~~~ N4["Sweep and<br/>purge"]
        end
        subgraph ST["Stores"]
            direction LR
            S1["Memory"] ~~~ S2["Conversations<br/>and episodes"] ~~~ S3["Goals, plans<br/>and evidence"] ~~~ S4["Permission trail<br/>decisions, grants, trust"] ~~~ S5["Archive<br/>and traces"]
        end
        PIPE --- BG
        BG --- ST
    end
    WD["Outside the process: model providers, search and forecast providers, tools"]
    SP <--> HUB
    HUB <--> WD
    click B "https://github.com/leonapivato/ai-assistant/wiki/Spokes" "What a spoke is and how it connects"
    click T "https://github.com/leonapivato/ai-assistant/wiki/Spokes" "What a spoke is and how it connects"
    click U "https://github.com/leonapivato/ai-assistant/wiki/Understanding-the-request" "The understanding stage and goal association"
    click G "https://github.com/leonapivato/ai-assistant/wiki/Understanding-the-request" "How a turn finds its goal"
    click I "https://github.com/leonapivato/ai-assistant/wiki/Investigating-the-request" "The planner-and-read loop"
    click V "https://github.com/leonapivato/ai-assistant/wiki/Execution" "Validation, permission and execution"
    click X "https://github.com/leonapivato/ai-assistant/wiki/Execution" "Validation, permission and execution"
    click R "https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle" "How the reply reaches the client"
    style PIPE fill:#dbeafe,stroke:#2563eb,color:#172554
    style BG fill:#f1f5f9,stroke:#64748b,color:#0f172a
    style ST fill:#fefce8,stroke:#ca8a04,color:#713f12
    style WD fill:#f8fafc,stroke:#94a3b8,color:#0f172a
```

Read top to bottom. A spoke delivers an input to the hub; the hub runs it through one turn and returns a reply. Between turns the hub's scheduler runs the jobs on the middle row. Everything the hub keeps lives in the stores; spokes keep no authoritative state. The bottom box is everything outside the process the hub calls: model providers, the search and forecast providers the owner configured, and tools. A box with a link has a page; a box without one is drawn so the shape stays honest, and is explained only in code and ADRs for now.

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
