**What is this system, and where does each part of it live?**

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eNrFVm1PG0cQ_iur40PbyFfjN-xYUaQYEEEiFGEDqep-WO_N-Vbs3V5392zcKPz2zuxxL0QQBVS1_gSz88zLszPP3pdA6AiCaRArvRUJN44tZsuM4c8Wq7XhecKOj06O_1gG81zfgmU8i5iFzGpjl8GfpSv9ImlAOKkzdnbZWOsgh2cY4lBJyNxj3PNY-s0QNTN6a8G8W5nuewd3zpew0VIABmL39_dsQbF1mtKBkhk8SgBZ9EQ983Nq6Yk-vl8PEfEh2zEepdI5QCqIFV_aRnIms1iblBOUKwYb6tYf_pxplhsdFWVYJDACw3bgfql6OOxRE1zhCTcslgre1Ed9PPrEpWLWadOyD9B-pgWmIn_LYq0w7Jun26__qDn4eEX0fixWbFn093tD5hJg3FppHc_cT5YJzPbMJVdT8ijgxemFJ4i5wmQvYPUDgfBo45mj9sLwPbtC6xXxROVElfWEfK3VQnJXEr_WXFWnp3h6mm3AOrmuzmkqcsXruNfoc82VjNCBZql0KlyijfwbKq_P6HV8B6Jwtel3AoKR8a6yXKLlEnK1-4GJm1HlM3BbgMwT9JK5O-_5xtbYmC8XZynXFlgKqTY7Fhudevs24bgfDwvKDPCoGpZzGqLfVrhIm6ZrodGvZKL2G_ieQlMoYAmo0jHTTsZS-PuxjesKfc_xSAArcqFTma3LuNUclytQA4Y-ttAbHH6ZhbGS68SxrTa3HY-LQAFeCtzlyESE9eMERvZH1pkkYE7b8RJW58TqJ09hVeK877UER8jYstt6hiCXFsWy7mZOTJ3g8NmOn6-W50ZGkDX6NKe-L8CkEpcL63AGl_mhYSHJhCGwEaSqg4eFdTVyRONuRCI3zTAjXMB3WKE1xPEMceQa4-zEm-aLb9Tg5ojmonAWS_YCgKOF0e2Updison-pG4OVWeBYiZdflDkQ3Lr2sdNaNVUdnrF3tCJUTGmZn7MnDVWVKEcl5OaoNAglxS2bsWWQOJfbabe7li4pVr_ipHUVoMbmJBm6y2VYy1Z3K29lt3yslgFibx5WgixMlg9YordMOtS3LMPRQL92wsV_nfDqNQkbZcSlC_HiQgN_FUCjg-EWeJFF2wOfDr72i89IL0nmvYR6vW0Xc_LvF_MRm-de8vCdyiKLTFhWqnY78-lrMjdi_xwNtJoZmBCLC0kQmdI6f5z5-jWZy8fB88fqBwX_RTFoNt2rQePYTvr5_0h6-ZqklyWjoZIxiJ1QUN8q6YWh94-eGpHgJwhZhP_MqxJbt8OXxGsSfqWo6V60Ah5DxzqDCzLd648OBrDqCK20me71xv3RaNhGokqUuDiK-_GkxkWr_ng8rnCTQW8yHLRxKEAPuFE8iOMaNxYDDlGF60Nv_2DUxqFQPuB6iHxb4w6G4-GkrnM_xkr5ozoXFQ5iAU2dgk_4_rDCjXuDuNdv426OKtwk5rGocW-HfLCafJsv6AQp3jSXUTD9EiDbKX29RxDzQrngayfADxk932UimOJDAp2gyOl1P5Ic35e0NH79B1Mm6aQ)

```mermaid
flowchart TB
    subgraph EDGE["Spokes and sensors"]
        direction LR
        subgraph CL["Clients"]
            direction LR
            B["Browser<br/>text and voice"] ~~~ T["Command line"]
        end
        subgraph SN["Sensors"]
            direction LR
            E["Any admitted spoke<br/>via informational events<br/>(no production sender yet)"] ~~~ C1["Calendar file*"] ~~~ C2["Mail store*"] ~~~ C3["Local files folder*"]
        end
    end
    subgraph HUB["Hub — the assistant's core"]
        direction TB
        subgraph PIPE["A turn"]
            direction LR
            A["Activation"] --> U["Understand"] --> G["Associate<br/>goal"] --> I["Investigate<br/>and plan"] --> V["Validate and<br/>authorize"] --> X["Execute"] --> Y["Verify"] --> R["Reply"]
        end
        subgraph BG["Between turns"]
            direction LR
            N1["Ingest<br/>propose memory from<br/>what a sensor read"] ~~~ N2["Observe and<br/>consolidate"] ~~~ N3["Re-rule held<br/>notifications"] ~~~ N3b["Notice upcoming<br/>calendar events"] ~~~ N4["Recover in-flight work,<br/>delete expired records"]
        end
        subgraph ST["Stores"]
            direction LR
            S1["Memory"] ~~~ S2["Conversations<br/>and episodes"] ~~~ S3["Goals, plans<br/>and evidence"] ~~~ S4["Permission trail<br/>decisions, grants, trust"] ~~~ S5["Archive<br/>and traces"]
        end
        PIPE --- BG
        BG --- ST
    end
    WD["Outside the process: model providers, search and forecast providers, tools"]
    CL <--> PIPE
    SN --> PIPE
    SN --> BG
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
    style CL fill:#f5f3ff,stroke:#7c3aed,color:#2e1065
    style BG fill:#f1f5f9,stroke:#64748b,color:#0f172a
    style ST fill:#fefce8,stroke:#ca8a04,color:#713f12
    style WD fill:#f8fafc,stroke:#94a3b8,color:#0f172a
```

Purple is what carries a person's requests; pink is what supplies observations. Blue is one turn, left to right. Grey is what the scheduler runs when no turn is running. Yellow is what the hub keeps. \* The three starred sensors are readers that run inside the hub process and read files on its machine; the wire path beside them is how a spoke would deliver observations, and nothing in production sends on it yet. A linked box has a page; an unlinked box is explained only in code and ADRs so far.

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
