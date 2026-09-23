**What is this system, and where does each part of it live?**

[ai-assistant](https://github.com/leonapivato/ai-assistant) is a personal assistant built around interchangeable language models, long-term memory and tools. One **hub** runs as a resident process and owns everything durable; **spokes** connect people and devices to it. This page is the map of the system as the code on `main` implements it. Every page below branches from a box here.

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eNrFVm1v2zYQ_iuE8lWaY8duMqMoUG9FEmBLDctJOtT7QFMniwhNaiRl1yv63_dQqmQ7RoE2GDZ9sOW7e-7l4d3RnyNhMorGUa7MVhTcevbbbKEZHlctV5aXBUunHxdRWponcovoz0YZnkxaEl4azeaTvXQC44k1W0f29dL23nj65BnXGdsYKejIwRymv5j1OmiV1Hsl6exZDjf3we9NtWSLanDeHzKjiVlyMiPtWWmNIOdYSZZl3POvqRm7-46EuxjT2-k7BHnLfGX1EfAY3BLUPm8DCKoND-q6aDCpNSkmdVl5uGJJ8obdw-5eZ2SdR8Wt9DqgnTNCck81eGW4arW30N7qDTkvV60-0FUqrlubB9g8cCVROQWmG6PKF8bKv6m1-gCrd59IVL4T_RGAZGW-ayUzSGZUqmPeuuM4omsSMp-Q3xLpmjL3A5zd9evCViiMOVNZHF9DHFeIxm3MaM2lOvF4NwDu_RLNtdnXKox2pqn_FHABwJ3xKLK2RUKwRtsgRFUKs5Z6dQoaho5HYWUXo6zsir6DlTQ0dYrWox-hIw10_E7r5x1b6wb1mKAJrKs7zHVdQKV0GN_TSGmo-hp95OK6VQ4gmzAy4pSoNNQ8JbuWzoUUvQX_NSwjIYMIvlCj9vj2tnL-1MUo9LIVhdzsOxV-xLMMO-a6l8dQPipRYZRDhtbFtQdHHP5iloNQwZ1HaGPU3l06Za9D44bZbSThrZE9HgiSJMHRNILJ9dFPoaR4YhO2iArvSzfu9VbSF9XyJzRHT5HRvAyjbXpcJhzchOn1va18kr12KQL7WHCsOeaChElXb7zCbJn0DA2nce6wOww4_68D3r8k4H5fYU4SX1Bi6a-KwuHD3bwgVh1aMLys6sFkYYsx_nWxoXuOk7n-95O5QfG8XkQslzpzYMKxZpceRr59SeT9Cv4WDWHKNNkEyUHHcaEZUx5HfnhJ5GZl1_yxbs3jZxwuu3ZW68HeGx4G_fB_BJ29JOisYTRRMiexE4q6UwXfuOtxK-GTi4JcLUEo3P1tYOd3ippZz6VS47NsSTyn2HmLARmfDUavLmgZC6OMHZ_1Lwej0fAQiaXQ4PJ-Psp_7nCvhpfDqw53ngPJD3HpvMVRLuiqwwl-xc-HLe6yf5H3BwsdxdEaDHKZRePPEapYh_9eGeW8Uj76Eke4tk260yIaY8VSHFVluNV-lRybd90Iv_wDHk0lSw)

```mermaid
flowchart LR
    subgraph SP["Spokes"]
        direction TB
        B["Browser<br/>text and voice"]
        T["Command line"]
    end
    subgraph HUB["Hub — one resident process per data directory"]
        direction TB
        subgraph PIPE["A turn"]
            direction LR
            A["Activation<br/>channel input"] --> U["Understand"] --> G["Associate<br/>goal"] --> I["Investigate<br/>and plan"] --> V["Validate and<br/>authorize"] --> X["Execute"] --> Y["Verify"] --> R["Reply"]
        end
        subgraph BG["Between turns"]
            direction LR
            N1["Ingest sources<br/>calendar, email"]
            N2["Observe and<br/>consolidate"]
            N3["Notify<br/>reconsider, upcoming"]
            N4["Sweep and<br/>purge"]
        end
        subgraph ST["Stores"]
            direction LR
            S1["Memory"]
            S2["Conversations<br/>and episodes"]
            S3["Goals, plans<br/>and evidence"]
            S4["Permission trail<br/>decisions, grants, trust"]
            S5["Archive<br/>and traces"]
        end
    end
    W["Model providers,<br/>search, forecast, tools"]
    SP <--> PIPE
    PIPE <--> W
    PIPE --- ST
    BG --- ST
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
```

Read left to right. A spoke delivers an input to the hub; the hub runs it through one turn and returns a reply. Between turns the hub's scheduler runs the jobs on the lower row. Everything the hub keeps lives in the stores; spokes keep no authoritative state. The right-hand box is everything outside the process the hub calls: model providers, the search and forecast providers the owner configured, and tools. A box with a link has a page; a box without one is drawn so the shape stays honest, and is explained only in code and ADRs for now.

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
