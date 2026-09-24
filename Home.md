**What is this system, and where does each part of it live?**

The hub is the assistant itself: everything that makes it one continuous agent, with one hub per data directory. Spokes are how it meets the world. A person reaches it through a client, which is a sense that hears them and an act that answers, bound together by a conversation. Providers are what it thinks and searches with, rented from outside the process.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eNq1V9tu4zYQ_RVCeWkBu45vsddYLBA7QdZoNg2iXLao-0BTI5sIJaokZcddbL69M5QlOUF2EQepn4Ihz-HMmZvyLRA6gmAUxEqvxZIbx67Hs5Thz-bzheHZkp2enJ3-NQvCTN-DZbO8c9jusaVeM7cExq2V1vHUsQTAWW9ba6OiWfB3wUO_SBoQTuqUnV_V1uqF8IL4IbXaVA-sl9wx6VgGRoBcgX1C-GNS-pG7x-mG8SiRzkHELPn-cW5an1aSM5nG2iScoFwxWEHqrD_8JdUsMzrKC1oLaQSGbcD9-uRxNL8QxOQcX50oSWx1EDqhIBxX95atpVvuEcUY-cZGry0Y752DB8d4GrGVlgKQiD0-PrJrelUnCR0omcIrPD2ekD7C5dy9IDgXPo1G54t9vD2mHKY6BdLrZSeqPypPPt9QkJ_zeenE05KSzoKKf1BJZZ0-IbycXvrkM5ebdB_vC0XkylcFadtsfmI3aL2hGiB3otJ6Rnet1UJyVxTVQnNVnk7xdJpivTq5KM8pN5niFe8t3rnlSkZ4gTJaXMrdUhv5L5S3vuKt0wcQuatMfxIQjIw3peUKLVeQqc0r8j4mz8fg1gCpF8g2GGqBKjO93keti7YPcoFBetexZzJtAUdAos2GxUYn3u5LilMf4aEBHpVFe9FBgj_mWNmrWgChcQAUolT3uj68pskVsCWo4mKqnYyl8Kmy9dU53r3AIwEsz4ROZLooeLlCPbjZdnoF6HluoVfY4zJtxkoulo6G133D4yJQgPmBhwyFiNB_oU1kX6HzNPTyODA0X3z0-0yv3_0c0eK-VqaMYCVhXfo_oSRMypNYqkq1Can7hUt8Gxu8NpOY5xrJ_G3LYq2wtl8RUEhD5m47H-4Bsn3CCcnPL74ySk_Cjh9a2CXGFlms2gQyaXEjVVkKyekz7C-sVWqhnZsrGUFaD8KQ8nkJJpE4P9APZ1CBbSKFJBNSYDxYAg08zK2rkH3qaCOWuGYqeoQL-Em2adJgBzaxq2rj-MybpmFtmobeFF4_m4F3JzuauqVMcUHQuxY4egLFtmhg1aW0wKilmM6dxZhH3scEVVK0rUgGgyEVQM-B6w0Et2732Gmt6nBop7OPNEBwBBcm_KOw3J0UBqEk1uCYzYKlc5kdtVoLdCmf_4a91VKAyzOjealbXDarmd1ay3vZKr4VZsEu0fV7Ed28hage4zgWmrhmmgb-yYGKYJf77H_knr6Fu14lP-W-fQt3sVz8vtvl-vqOXFdv4boqImwqGYPYCBps2-8Gt8E94DsPJ5gaHURz4DE0rDNYJqODTv-oC_OG0Eqb0UF70On3e7vI8GKLi6O4Ew8rXDTvDAaDEjfstoe97i5ucl7i-nE3jivcQHQ5RCWuA-3Do_4u7nhS4g7xxV6Fax_xbo9Xfvb63U70BFf56X8V7kOPd-el282IW_xgN3wz6rFuSXbUG_SG812y03fkwvm2JWujFB8qsuJmiTuMUXq-i8Mh-Cbhw-sSB7GAGif4kB_2Styg3Y3bnV3c3UmJG8Y8Fs-DfuZn0AgS3BtcRsHoW4A9ltB_RBHEPFcu-N4I8NNMh5tUBCPcG9AI8ow-Uk4kx3WSFMbv_wGdDUdG)

```mermaid
flowchart TB
    subgraph EDGE["Spokes — how the assistant meets the world"]
        direction LR
        subgraph SN["Sensors — what it perceives"]
            direction LR
            E["Any admitted spoke<br/>via informational events<br/>(no production sender yet)"]
        end
        subgraph CL["Clients — whom it talks with"]
            direction LR
            B["Browser<br/>text and voice"] ~~~ T["Command line"]
        end
        subgraph AC["Actuators — what it acts through"]
            direction LR
            AN["none yet"]
        end
    end
    subgraph HUB["Hub — the assistant itself"]
        direction TB
        subgraph PIPE["A turn"]
            direction LR
            A["Activation"] --> U["Understand"] --> G["Associate<br/>goal"] --> I["Investigate<br/>and plan"] --> V["Validate and<br/>authorize"] --> X["Execute"] --> Y["Verify"] --> R["Reply"]
        end
        subgraph BG["Between turns, on its own"]
            direction LR
            N1["Ingest<br/>propose memory from<br/>what a sense read"] ~~~ N2["Observe and<br/>consolidate"] ~~~ N3["Re-rule held<br/>notifications"] ~~~ N3b["Notice upcoming<br/>calendar events"] ~~~ N4["Recover in-flight work,<br/>delete expired records"]
        end
        subgraph IS["Internal senses"]
            direction LR
            K["Clock and<br/>calendar view"] ~~~ C1["Calendar file"] ~~~ C2["Mail store"] ~~~ C3["Local files folder"]
        end
        subgraph ST["What it keeps"]
            direction LR
            S1["Memory"] ~~~ S2["Conversations<br/>and episodes"] ~~~ S3["Goals, plans<br/>and evidence"] ~~~ S4["Permission trail<br/>decisions, grants, trust"] ~~~ S5["Archive<br/>and traces"]
        end
        PIPE --- BG
        BG --- IS
        IS --- ST
    end
    WD["What it thinks and searches with, rented from outside:<br/>model providers, search and forecast providers, tools"]
    EDGE <--> HUB
    HUB <--> WD
    click B "https://github.com/leonapivato/ai-assistant/wiki/Spokes"
    click T "https://github.com/leonapivato/ai-assistant/wiki/Spokes"
    click U "https://github.com/leonapivato/ai-assistant/wiki/Understanding-the-request"
    click G "https://github.com/leonapivato/ai-assistant/wiki/Understanding-the-request"
    click I "https://github.com/leonapivato/ai-assistant/wiki/Investigating-the-request"
    click V "https://github.com/leonapivato/ai-assistant/wiki/Execution"
    click X "https://github.com/leonapivato/ai-assistant/wiki/Execution"
    click R "https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle"
    style PIPE fill:#dbeafe,stroke:#2563eb,color:#172554
    style SN fill:#fdf2f8,stroke:#db2777,color:#831843
    style CL fill:#f5f3ff,stroke:#7c3aed,color:#2e1065
    style AC fill:#f0fdf4,stroke:#16a34a,color:#14532d
    style AN fill:#ffffff,stroke:#94a3b8,stroke-dasharray:4 3,color:#64748b
    style E fill:#ffffff,stroke:#94a3b8,stroke-dasharray:4 3,color:#64748b
    style BG fill:#f1f5f9,stroke:#64748b,color:#0f172a
    style IS fill:#fdf2f8,stroke:#db2777,color:#831843
    style ST fill:#fefce8,stroke:#ca8a04,color:#713f12
    style WD fill:#f8fafc,stroke:#94a3b8,color:#0f172a
```

Pink is sensing: the roles at the edge that ADR-0094 names, and the senses built into the hub, which read the clock and files on its own machine. Purple is a client, a sense and an act bound into a conversation. Green is acting on the world, and no actuator spoke exists yet. The dashed boxes are paths that exist with nothing on them. Blue is one turn, left to right. Grey is what the scheduler runs on its own when no turn is running. Yellow is what the assistant keeps, and nothing durable lives anywhere else. A linked box has a page; an unlinked box is explained only in code and ADRs so far.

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
