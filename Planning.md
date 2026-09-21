[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → **Planning**

**How does the hub turn a request into a plan, gather missing information, and decide when to hand the plan to Execution?**

The planner proposes work from the request, available context, and capabilities advertised by the hub. Orchestration—the code coordinating the hub's work—services requests for evidence and decides whether another planning pass is allowed. The output is a **final plan for this turn**, with zero or more proposed steps.

## The map

For the current investigation implementation, use [Investigating the request](https://github.com/leonapivato/ai-assistant/wiki/Investigating-the-request). The map below reflects the earlier two-call design at its cited revision; the current loop supports further bounded rounds under ADR-0251. Its read-and-revise limits are not the current implementation baseline.

For the six-phase design and its distinction between a retained goal, an attempt and a turn, start with [Task lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Task-lifecycle). Phase 1 is documented separately as [the current implementation](https://github.com/leonapivato/ai-assistant/wiki/Understanding-the-request) and [the proposed design](https://github.com/leonapivato/ai-assistant/wiki/Understanding-an-activation-proposed-design).

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJytVk1v2zgQ_SsD5tCLtUYTO2mFRRfGOu4GKVonLdLsWj2MpJFFWCK5JOUPJPnvC1Jftpu9GPVNFGfemzdvxnpiiUyJhSwr5CbJUVv4No0EAMDNImI3gluOBagChSANXKjKmt9jPfzwUWIxgEQKS1s7AFrzlERC_h2KFEwuNwIyXpCJ2A8Igg_wUCc2VbzUqHKYf1pEbO5Sc7GM2I_6tfs9LCJ2T5gCpmvSlhtKIUGFMS-43YHAkmoWmZYl2JzASlmApiU3Vu9awHmfcd5CkQalpZKGDKAvrKMsleVSoMuDKWj6tyJj21x3Tw2l5pzSPyL20gPcuVvPf5N5hkl_2tV67Ur6iDYn3Wl1ULL7TZ4i9q3SAhTpkjdCezKG9JonXCwdaI90v4jYV_-KwObctOTemLqGFRdpneWLIMDMkgYU0rH4Cfzel3m7iNgtkfq5oT6hrGwiS9_SPppE2j_c-jRTr9aaGy6FM0nKnbSmS1ZwVx8YtNxk_FjLaVthCGihlMaCFAS6SfjcOqm_-1lCVmmvbn9rtojYjIvGv5BJXYtkK103_R_SEqSGUmoCY0kd1jVpUoew8opsubFcLH22Z5gd9_6z7A47RWZejcdFxP6UwnJROafC9ZaSygni4eqbScGTFdxAxHJrlQmHwyW3eRX_lshyWJAUqPgarRwiD9AYbiwKO9zwFR82vg7q6YwYROx7jtbPRV7FYCqlCk7GQbuzZpoH4DqxcTeTHMWSDEjRyRexfV4Pp_CadMMb9MMb-OFtSPIkB6lIoxOjHmvPsB3knnpMmWsSYZLX_F0jEiyKQ57zU_ULliQaHp7bX3Lj1oPfFFhATN72zcY4xLw7BdOtkqBbMRCxKWVc-CnxbaEtlqpwLckAjxbSPvjkZPBupTS9oBo4lxsPZ6DEHcTUrB5KD3HvfxGu07nzaY1k-hVbMzlEvv1lFaNtpXV_Y5rHlaUjsOnJfurnqMVqlnq7gHsbKzRHsLOTxi1x7glqg_6vo7yhBKC__IqbH0-B3ltoELEvioRvKrXHUKJqYYzdFQRz92lQhGdpTJjRwFgtVxSenY8vLygeJLKQOjx7e3U-Ho_2wx7bsCRL6KoLe3uJFyPswkbji_P0AO1THSek6LEuR1ejd3HzGGx4avPwXG3bgxRNjlrjLhzDeD_Z9cMryd6P8CJ-92osG7CSdIk8ZeETszmV7oMrpQyrwrKXAcPKyq87kbDQ6ooGrFIpWppyXGos68OX_wBRKUmo)

```mermaid
flowchart TD
    I["Initial planner inputs<br/>Goal, context, evidence<br/>and shown files"] --> V
    subgraph PL["Planning"]
        V["Read advertised capability names<br/>from the tool registry"] --> P
        P["Planner proposes a plan<br/>and optional read request"] --> Q{"Read requested?"}
        Q -->|Yes| A
        subgraph EV["Gather evidence"]
            A{"Turn permits<br/>read servicing?"} -->|Yes| R["Service this request's read kinds<br/>One after another"]
            R --> K["Keep evidence<br/>and read outcomes"]
        end
        K --> D{"Revision conditions<br/>and limits satisfied?"}
        D -->|Yes: at most one revision| V
        D -->|No further revision| F["Final plan for this turn<br/>Zero or more steps"]
        A -->|No: keep existing plan| F
        Q -->|No| F
    end
    F --> X["Continue to Execution"]

    click I "https://github.com/leonapivato/ai-assistant/wiki/Planner-inputs" "What the hub supplies to the planner, and what changes on revision"
    click V "https://github.com/leonapivato/ai-assistant/wiki/Advertised-capability-names" "Which operation names the registry supplies before each planning call"
    click P "https://github.com/leonapivato/ai-assistant/wiki/Plan-generation" "How a proposal becomes a plan"
    click Q "https://github.com/leonapivato/ai-assistant/wiki/Read-request" "Definition and examples of a read request"
    click A "https://github.com/leonapivato/ai-assistant/wiki/Read-servicing" "When and how reads may be serviced"
    click R "https://github.com/leonapivato/ai-assistant/wiki/Read-servicing" "How the hub services requested reads"
    click K "https://github.com/leonapivato/ai-assistant/wiki/Read-servicing" "What a read contributes"
    click D "https://github.com/leonapivato/ai-assistant/wiki/Plan-revision" "What permits another planning pass"
    click F "https://github.com/leonapivato/ai-assistant/wiki/Action-plan" "Definition and example of an action plan"
    click X "https://github.com/leonapivato/ai-assistant/wiki/Execution" "Open the execution map"
    style P fill:#dbeafe,stroke:#2563eb,color:#172554
    style X fill:#dcfce7,stroke:#16a34a,color:#14532d
    style PL fill:none,stroke:#64748b,stroke-width:2px,stroke-dasharray:5 5
    style EV fill:none,stroke:#94a3b8,stroke-dasharray:5 5
```

The read-servicing box handles several requested kinds without calling the planner between them. The return arrow makes at most one revision with accumulated evidence and refreshed capability names. That revised plan may request another servicing, after which no further planning pass is allowed. Select a node to open its explanation.

## Reading the map

**Start with the inputs.** Select the first box to open [Planner inputs](https://github.com/leonapivato/ai-assistant/wiki/Planner-inputs): the exact inputs, where they come from, and what changes on a revision. Before the first planning call, the hub forms the goal from the user's message, assembles current context, gathers conversation and relevant stored records, and obtains the shown-file listing. Empty-read facts start empty. The next box supplies capability names immediately before calling the planner.

**Supply capabilities, then generate a proposal.** The hub gives the planner the capability names from the same registry Execution uses. A proposal names capabilities and parameters; it can also request evidence. [Plan generation](https://github.com/leonapivato/ai-assistant/wiki/Plan-generation) explains the inputs, model response, and conversion into a plan.

### Read requested?

This decision checks whether the plan carries a usable [read request](https://github.com/leonapivato/ai-assistant/wiki/Read-request). That definition shows what a request contains and how it differs from an action step. A proposal can contain both steps and reads; requesting evidence does not discard the steps. If there is no read request, the current plan goes straight to the handoff.

**Service the requested evidence.** Each plan can carry one read request, containing at most one ask of each kind. The turn must permit servicing; the hub then considers the requested kinds in a fixed order, applying their checks and shared record allowance. [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) opens up that inner loop, including refusals and failures.

**Decide whether to revise.** This decision happens **after servicing returns**, not between read kinds. If the conditions allow it, the planner produces one revised plan, which can request another set of reads. Those reads can inform the reply but cannot trigger a third planning pass. [Plan revision](https://github.com/leonapivato/ai-assistant/wiki/Plan-revision) explains the conditions and stopping paths.

A clarification answered by the user becomes context for a later conversational turn. That exchange belongs to [Request lifecycle](https://github.com/leonapivato/ai-assistant/wiki/Request-lifecycle); it is separate from the read-servicing loop shown here.

## What passes to Execution?

The final [action plan](https://github.com/leonapivato/ai-assistant/wiki/Action-plan) is the proposal being used for this turn. It may be the first plan or its revision, and it can still be incomplete. Evidence gathered after the last planning call remains available for the reply, even though the plan has not incorporated it.

**Continue to [Execution → the map](https://github.com/leonapivato/ai-assistant/wiki/Execution#the-map).** Execution handles the proposed steps through tool selection, argument validation, and permission checks. A plan with no steps proceeds to a reply without starting an execution. The handoff does not establish approval or success.

## Example

> Reserve the campsite we used last summer for September 19–20, 2026, for two people.

Assume a booking capability is advertised. The first proposal supplies the dates and party size and asks for the previous campsite. A permitted memory read supplies its identifier. If a revision is allowed, the new plan includes that identifier and reaches Execution.

If revision is unavailable, the first plan remains in use. Under a booking contract that requires the identifier, Execution must reject the incomplete arguments. Finding the previous campsite also establishes nothing about availability for the new dates.

The [worked artifacts](https://github.com/leonapivato/ai-assistant/wiki/Plan-generation#example) show the first response, returned evidence, and final plan.

## Explore deeper

| Page | What you’ll understand |
| --- | --- |
| [Planner inputs](https://github.com/leonapivato/ai-assistant/wiki/Planner-inputs) | What information is supplied to each planning call. |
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

Input labels and their linked explanation rechecked at [7fbc7eac](https://github.com/leonapivato/ai-assistant/commit/7fbc7eacb74b564c7ca1d91a90787da79916824d), on 2026-09-11, against [LearningLoop._turn and _planned](https://github.com/leonapivato/ai-assistant/blob/7fbc7eacb74b564c7ca1d91a90787da79916824d/src/ai_assistant/orchestration/loop.py), under ADR-0228 §1, ADR-0230 §3, and ADR-0240 §7. The revision arrow returns to the capability read; it does not repeat initial context assembly, retrieval, or file listing. The six planner arguments are detailed on Planner inputs.

- **Proposal:** [ADR-0211](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0211-the-planner-is-told-which-capabilities-exist-and-an-act-nothing-advertises-is-declined.md) §§1, 3–7 and [ADR-0226](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0226-the-planner-names-one-more-read-beside-its-plan-and-the-loop-services-it-into-the-supply.md) §§4–5, checked against [planner conversion](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/planning/planner.py) and [LearningLoop.respond and _planned](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/loop.py). Capability names inform proposals; they grant no permission.
- **Servicing and revision:** [ADR-0228](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0228-a-serviced-read-may-revise-the-plan-once-and-the-turn-stops-looking-at-a-bound-or-a-deadline.md) §§2–5 and [ADR-0240](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0240-the-planner-asks-by-window-and-label-and-an-empty-structured-read-sends-it-back-to-plan.md) §§5–7, with [ADR-0242](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0242-the-act-that-trusts-a-destination-has-its-own-surface-and-a-search-that-did-not-happen-is-explained-in-the-reply.md)'s reporting amendment. The map separates the turn's audience gate from checks within servicing. Its revision branch groups conjunctive conditions; it does not prescribe their diagnostic order. Detailed evidence is retained on Read servicing and Plan revision.
- **Handoff:** [ADR-0170](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0170-a-reply-is-not-a-tool-the-turn-composes-its-answer-and-the-outcome-carries-it.md) §§5–6, [ADR-0176](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0176-a-planner-may-decline-to-name-a-capability-and-the-decline-is-asserted-rather-than-empty.md) §6, and [ADR-0145](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0145-arguments-are-checked-before-anyone-is-asked-and-one-dialect-is-read.md) §§1, 4, checked against [engine](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/engine.py) and [step runner](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/runner.py). Zero steps starts no execution. Missing required arguments prevent a call. The campsite capability and contract are illustrative.
- **Scope:** The map follows the path where plan generation succeeds; generation errors are shown on its child page. Replanning after an execution result remains a separate design question in [#2202](https://github.com/leonapivato/ai-assistant/issues/2202).
- **Two levels of repetition:** [ADR-0226](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0226-the-planner-names-one-more-read-beside-its-plan-and-the-loop-services-it-into-the-supply.md) §1, [ADR-0240](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0240-the-planner-asks-by-window-and-label-and-an-empty-structured-read-sends-it-back-to-plan.md) §5, and [ADR-0228](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0228-a-serviced-read-may-revise-the-plan-once-and-the-turn-stops-looking-at-a-bound-or-a-deadline.md) §§3, 7, checked against [ReadRequest](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/core/types.py), [service_read_request](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/reads.py), and [LearningLoop.respond](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/loop.py). One request admits at most one ask per kind. Servicing handles requested kinds sequentially without a planner call between them. A revision can request a second servicing with a fresh ten-record allowance; no third planning call follows.

</details>
