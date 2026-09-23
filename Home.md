**What is this system, and where does each part of it live?**

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eNrFVm1v2zYQ_iuE8tWa45fUrlEUqJMiCbC6RuQkHZZ9oKmTRYQSNZKykxXNb98dZb04WIYlGDZ_su-Fd_fc3XP-HggdQzALEqV3IuXGsdX8Lmf4seV6Y3iRsmj5610QFfoe7F3wW6WkTywNCCd1zn6-aqVzNJ4bvbNgPqxN_6ODB8d4HrOtlgIOHlih6anOMtIqmbdKyONnOVxc07sX5ZrdlcPjwZjpHJgBK2PIHSuMFmAtK8CwmDu-T02bxxcSrms8iLG8XH7GIJ-YK01-4PhytfT5RE6o2nJSoyMLw4_sGqXXeQzGOqyvlp6TrbVaSO7A47PRXNXaS9Re5luwTm5qPYFTKN68e4M2N1xJrBMI18qodKk28g-orb6h1ecHEKVrRL-QIxiZPNaSK5RcQaEOUWrAPwBnTpnPwe0Acg-QfQVCi4EvbIOF-XSxX4W2wDLIsEcsMTrz8l3KcVaYhdxqg-3lHrenpye2GOILX9c4VNu2aqHRrkKisRv5mkJTKmApqMow104mUvj-2NZ0jbYLVAlgZSF0JvNN9S5XCAI3DLY4Xa3D2L8t9BbHTOZhouQmdWynzX3P-8WgAJsCDwUiEWP-QpvY_gNwowVtmK_a1gNO1ePwYCAacuZSrAfHfz_qrwD_lMA_rUtKpGrAOiVQv3CpmMVdgZcTXQz8vESLv8qdtjgi_9ckFVFSX3z762yioacDHH9jq0418w-FtEhTTSci6vI5Lo7t-d3oWG6JEURTYkQ9W4LJpLWUhzNY7r5ZQpIIn8BCsM09VJbWNZ4ntKpGpHLbLiK6C_ibjhKFIFQhrkuHEc-9KFo9I7fbM5rp0jX93fd2xjIsVtFPqsZgZhY4ZuJpNEGkBbeuq3ZaqzaraMk-ULuQMysBfqkkt2eVQCgp7tmc3QWpc4Wd9fsb6XC6fsIl6CvQOS-IzXSfy5AjcERhrr-T97Jf3wH0vd1vK0mYtD67VO-YdAw3M8fOo1034Oq_Dnj9loAtaSMfhNiX0MDvJdBk4HMr7FPZtcDd4RvPSYyonPE9u_tT0E3m_N9P5gKL556Nca_zGMnCWVYdlG7ky7dEbu_QSzDQ5uVgQkwuJLZiSuviMPLNWyJXd8vjx5pbhz97dN_rRfbL3hp2g377P4JevSXoVYVoqGQC4lEQM--7SnRg6DTTHRApWC_BUHiQ6sDWPeKR85SDrK5mR_EaeAI96wwuyOxoePJuBOue0Eqb2dFgMjw5GXc9o8XeL4mTYTJt_OL1cDKZ1H7T0WA6HnX9kM_2foPkJHnf-L0bT8bTJt5xghH5QbxV7QeJgDae4FN-PK79JoNRMhh2_W7Par9pwhPR-L0f89F6-jxe0Asy7BiXcTD7HiBqGf29jSHhpXLBj16A_5V09JiLYIZ8D72gLOgPxJnkeAaySvjjT2GAo7c)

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
            N1["Ingest<br/>propose memory from<br/>what a sensor read"] ~~~ N2["Observe and<br/>consolidate"] ~~~ N3["Re-rule held<br/>notifications"] ~~~ N3b["Notice upcoming<br/>calendar events"] ~~~ N4["Recover in-flight work,<br/>delete expired records"]
        end
        subgraph SN["Sensors — readers inside the hub process"]
            direction LR
            C1["Calendar file"] ~~~ C2["Mail store"]
        end
        N1 --> SN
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
    style SN fill:#fdf2f8,stroke:#db2777,color:#831843
    style BG fill:#f1f5f9,stroke:#64748b,color:#0f172a
    style ST fill:#fefce8,stroke:#ca8a04,color:#713f12
    style WD fill:#f8fafc,stroke:#94a3b8,color:#0f172a
```

Blue is one turn, left to right. Grey is what the scheduler runs when no turn is running. Pink is the sensors it reads from: readers that live inside the hub process today, not spokes. Yellow is what the hub keeps. A linked box has a page; an unlinked box is explained only in code and ADRs so far.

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
