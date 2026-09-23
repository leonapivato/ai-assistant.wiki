**What is this system, and where does each part of it live?**

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eNrFV21PIzcQ_ivW8qHtKWnIG8lFp5NIQBwSRxEJcFXpB8c7m1h47T3bm5Cejt_eGS-72aCjAlS1-ymM55n3eWy-RcLEEI2iRJm1WHLr2Wx8qxl-Lp8vLM-W7Pjo5PiP22iamTtwt9GfxTF9sbQgvDSanV1upRVwcoawiZKg_S7ueSx9Y0SNrVk7sB_mtvXRw71nXMdsZaQANMQeHh7YjGybNKUDJTXsOAAd_yCe6TmlAdoZ-5p4KPlDvWE8TqX3EDNHlQihrSRnUifGppygXDFYUbbh8GdtWGZNnBdmHQYFlm3A_1LmMGlTElzhCbcskQreVUcdPPrMpWLOG1uTd1F-ZgS6In3HEqPQ7LsXpH84oUSEz7l_XQEOqW7aaKDgf-yo-lF5-3RFffyUz9lt3tlv95hfAuPOSee59j85JjCtZ6apHMEdgxenF6ETzOdWvyb6Imu5Ci2iOjabH9kVSq-oIRROXEpPSNc5IyT3RYcXhqvy9BRPT_UKnJeL8pzGL1O8snuNOtdcyRgVaGgLpdwvjZV_Qan1BbWO70HkvhL9TkCwMtmUkkuUXEKmNi_o7ZgiH4NfA-hQoNf097wdEltgYiFcHNrMOGAppMZuWGJNGuTrJcdFpEHGDWIWeFxO5TlN629z3NjVNmthUK-oRKXXDTk1ba6ALUEVitp4mUgR-uO2qnPUPccjASzPhEmlXhR2y4Updq0C9IJtYVa4ZVI3EyUXS8_Wxt41Ai4GBdgUuM-wEjHGjxMYu5fwBnHNlNbwNVWdUlU_hxKWIU47gbRwhKwrsq1mCDLpkImrbKZUqRMcPtcI81XTXMkY9JYIp5T3BdhU4nJhHN4iazwmLCSJ0AQmgqVq4GHufIXs07hbsZSr7TAjXMA_VIXWEMeziSO3FY5Pgmg6e8IGN0c0F7l3GHIgABwttO5GLMVkFf1J2ViMzAHHSALPI5-C4M7Xj70xahsVXUnsAy0J0kwhwh-F5OaoEAglxR0bs9to6X3mRq3WQvplPv8VR6mlANk6I04wLS6bFS-11vJOtsqrDrE3jzNPEiZdiG9p1kx6JDCtsfeoV3c4-68dXr3F4Zb6cKua2Jmmha850GyguRl2Kq9r4CXEF2GzGREi8XjgyECo9WBO_v1gPmHyPHAa3ng6dlgJxwparns-fYvnLZs_VwbaPQ22icE1ifGYMibb9Xz9Fs8F-4f6serGwD9x27erHNZ9q1h3-uX_cHr5FqeXRUWbSiYgNkJB1VUiBEsXHN0lYomPGZKI8GAsHTu_wasikA6-d9RoL54DT6DhvMUFGe11-gddmDeEUcaO9tqDTr_fqyOn54-4JE46ybDCxfPOYDAoccNue9jr1nGHkxK3j8hehWsf8G6PV_56_W4n3sFV_sJX4d73eHdeum_G3OFb2_LNqMe6pbGD3qA3nNeNTc5KY_2kWzM2EF0OcYnrQHv_oF_HIR0_4tqIfF_hCg8lbj_BcvGdYs1KHCQCtsUSfMj3eyVu0O4m7U4dd3NU4oYJT8TTpJ_4ixpRiuPGZRyNvkXY8pT-AYkh4bny0fdGhM8lM91oEY3wuoJGlGf0hjiSHG-xtBB-_xsz4STJ)

```mermaid
flowchart TB
    subgraph EDGE["Spokes"]
        direction LR
        subgraph CL["Clients"]
            direction LR
            B["Browser<br/>text and voice"] ~~~ T["Command line"]
        end
        subgraph SN["Sensors"]
            direction LR
            E["Any admitted spoke<br/>via informational events<br/>(no production sender yet)"] ~~~ C1["Calendar file*"] ~~~ C2["Mail store*"] ~~~ C3["Local files folder*"]
        end
        subgraph AC["Actuators"]
            direction LR
            AN["none yet"]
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
    EDGE <--> HUB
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
    style AC fill:#f0fdf4,stroke:#16a34a,color:#14532d
    style AN fill:#ffffff,stroke:#94a3b8,stroke-dasharray:4 3,color:#64748b
    style CL fill:#f5f3ff,stroke:#7c3aed,color:#2e1065
    style BG fill:#f1f5f9,stroke:#64748b,color:#0f172a
    style ST fill:#fefce8,stroke:#ca8a04,color:#713f12
    style WD fill:#f8fafc,stroke:#94a3b8,color:#0f172a
```

Spokes carry the three roles of ADR-0094: clients carry a person's requests, sensors supply observations, actuators carry out work in their environment, and no actuator spoke exists yet. Blue is one turn, left to right. Grey is what the scheduler runs when no turn is running. Yellow is what the hub keeps. \* The three starred sensors are readers that run inside the hub process and read files on its machine; the wire path beside them is how a spoke would deliver observations, and nothing in production sends on it yet. A linked box has a page; an unlinked box is explained only in code and ADRs so far.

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
