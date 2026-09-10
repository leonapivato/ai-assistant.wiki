[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Execution](https://github.com/leonapivato/ai-assistant/wiki/Execution) → **Permission and approval**

**How is a selected call allowed, refused, or paused for the user's answer?**

This process starts after [Tool selection](https://github.com/leonapivato/ai-assistant/wiki/Tool-selection) has chosen a tool for an action step. The hub prepares the complete call, obtains a policy ruling, and records the decision before it can authorize execution. A confirmation pauses that same work until the user answers.

This page covers action steps. Planning's evidence reads follow the source and authorization rules on [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing).

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJytVV1vGzcQ_CsL-lWqkjqJWyFIYUsFGhSNLSdBbOjysCb3LEI87pVcWlEt__eCPH2cgqIPRl55Mzu7wx3eo9JsSI1V7XilFxgEPk0rDwDwfl6pj-RICxkQZvf2LozeoTfQOvSeDGC4Tw15iZX6CsPhO7iYV-oqUIuBQBYEmpvWkRBodB39wnoD6NdgbNSOYwpUqa-d4EWpMc012Fm9BkPaGoqFeE2aQ6YaCIQG7lAvCyBa9vsS01Li8rFSHZ4McBLNDf1WqacOc5kxm3PneLWBm3mGSgoehOH3b6STWPZFcuLQNkXR-gdeEmCSBQf7D5ky0F61qzglv97Ah_lOGwLVKWI395TBs2wLfUecsK9taDYwm1fqT6K2eBeF2iIed3ewN_EqUCQvoDsiSt-CWbHgfF6pz5ECoI8rCp2HuWzY-fJ3onhEPC_EyWOlZttPRX6vGsU6Bw_orIGaAwSKqWkz7uDtpAz0gTfweV6pCfo8dAHmhbBx287_WNJVuKW4gevDJgSK7B4oFmd6Nf5zKwo4Hc12XWa77e_FAXVo__ZoNfpn28utfHeondVLeA-VWoi0cTwa3VtZpLufNDcjR-yxtQ8oPEI7xBhtFPQyWtmlHX1idsPuTkuHUKk_eLWNi9chxyWnDWzcX32l-rLT58heUWhszGEZHlIDlfqyQAE8rEW7x-3TlfsStD4et3H5I9v4i9Bbfw9cA2b7B2DIrwfdBnZrfqw-e4765Cgwu-mz9SlnJRLForgNzbHi9Y-cN1859nYwPxYUYn6ErMReOPsd3Dyng_2bVnQn7MX6RLCysujS9P2j1ilGWTuCGdTWufFJTfWpPhtECbyk8Yn59ezsxZuBZsdhfHL2y-nrF3WfdrOlGV1rOtBevsHTV7ijvXz1-vRnowaqodCgNWr8qGRBTf4bGaoxOVFPA4VJ-OPaazWWkGigUmtQaGrxPmDTHT79C3VQU_Q)

```mermaid
flowchart TD
    I["Selected tool<br/>and planned arguments"] --> B["Prepare the complete call<br/>Bind any disclosure"]
    B --> D["Policy decides<br/>Record and read back decision"]
    D --> O{"Recorded outcome?"}
    O -->|Allow| X["Return to Execution<br/>Claim and invoke authorized call"]
    O -->|Deny| N["Record refusal<br/>Do not invoke"]
    O -->|Confirm| Q["Keep the step and selected call<br/>Present confirmation"]
    Q --> A["User answers<br/>the recorded question"]
    A --> C{"Question and call<br/>still valid for resumption?"}
    C -->|No| U["Cannot resume this answer<br/>Do not invoke"]
    C -->|Yes| R["Policy resolves the answer<br/>Record and read back resolution"]
    R --> Y{"Recorded resolution?"}
    Y -->|Allow| X
    Y -->|Deny| N

    click I "https://github.com/leonapivato/ai-assistant/wiki/Tool-selection" "How the concrete tool is selected"
    click D "https://github.com/leonapivato/ai-assistant/wiki/Permission-decision" "What a recorded permission decision contains"
    click O "https://github.com/leonapivato/ai-assistant/wiki/Permission-decision" "Meaning of allow, deny, and confirm"
    click Q "https://github.com/leonapivato/ai-assistant/wiki/Confirmation" "What the user sees and answers"
    click R "https://github.com/leonapivato/ai-assistant/wiki/Permission-decision" "How a resolution refers to its question"
    click X "https://github.com/leonapivato/ai-assistant/wiki/Execution" "Continue with the authorized call"
    style Q fill:#fef3c7,stroke:#d97706,color:#78350f
    style X fill:#dcfce7,stroke:#16a34a,color:#14532d
```

Read downward. The answer path resumes the recorded call; it does not return to tool selection. While the question is unanswered, the step remains paused. A call that cannot be bound, or a decision that cannot be recorded and read back faithfully, stops before invocation.

## How it works

**Prepare what would actually run.** The selected tool and the plan's arguments form the request. If information would leave the hub, the call also binds the relevant account, destinations, and payload. A decision about a vague intent such as “send an email” cannot authorize a different concrete message.

**Use the recorded decision.** Policy returns a ruling; orchestration binds it to the request, records it, and reads it back. [Permission decision](https://github.com/leonapivato/ai-assistant/wiki/Permission-decision) explains the distinction. Allow, deny, and confirm are all recorded. Permission to proceed is still not a successful execution result.

**Pause on confirm.** The hub preserves the pending step and selected tool, then the client presents a [Confirmation](https://github.com/leonapivato/ai-assistant/wiki/Confirmation). The system supplies no default approval when the user is absent. A policy denial takes the refusal path without asking the user.

**Check the answer before resolving it.** The answer must concern the recorded question, the matching step and execution, and work still awaiting approval. Any recorded expiry applies. Disclosure details must still match the approved call. A stale, mismatched, or no-longer-resumable answer cannot be turned into authority for different work.

**Record the resolution too.** Policy resolves the valid answer, and the resulting decision names the question it resolves. An allowing resolution continues to Execution; a denying resolution records refusal. An approving answer is not a route around the checks that still apply.

The “cannot resume” exit is distinct from a recorded denial: it can leave the work paused, with no new resolving decision. Refusal never causes the hub to try the next tool candidate.

## Example

The assistant proposes emailing a trip summary to Ana. Selection chooses an email tool. The complete call identifies the sending account, Ana's address, and the message content.

If policy requires confirmation, the client shows that call and the reason for asking. Approving it can release the same message to the same recipient after the resume checks. Adding another recipient or changing the message requires authority for the changed call. If the user refuses, the message is not sent and the refusal stays in the record.

## Explore deeper

| Page | What you’ll understand |
| --- | --- |
| [Permission decision](https://github.com/leonapivato/ai-assistant/wiki/Permission-decision) | Definition and example of the recorded ruling and the call it covers. |
| [Confirmation](https://github.com/leonapivato/ai-assistant/wiki/Confirmation) | Definition and example of the question presented to the user. |

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Tool selection](https://github.com/leonapivato/ai-assistant/wiki/Tool-selection) | How the tool is chosen before permission is considered. |
| [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) | The separate checks for evidence gathering during planning. |

<details>
<summary>Sources and verification</summary>

Design and implementation inspected at [4e150836](https://github.com/leonapivato/ai-assistant/commit/4e150836f0a3b95352d36ce98bd41b123aecfef9), on 2026-09-10. Source review; examples are illustrative.

- [ADR-0021](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0021-permission-decisions-and-the-audit-trail.md) and [ADR-0037](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0037-joining-selection-permission-and-execution.md) §§2–5 establish ruling, recording, and resumption. [ADR-0041](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0041-a-refusal-is-recorded-in-one-transition.md) preserves direct denial without a confirmation pause; [ADR-0059](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0059-a-durable-robust-confirmation-record.md) supplies the durable expiry and recovery rules.
- [ADR-0148](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0148-an-egress-call-is-authorised-as-one-whole-and-nothing-in-it-moves-after-the-ruling.md) binds authorization to the complete disclosure call. Its recorded supersessions by [ADR-0192](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0192-an-authorisation-is-spent-by-the-act-it-authorises-and-the-trail-gains-an-invocation-row.md) and the search decisions do not make this action-step map a universal web-search flow. [ADR-0233](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0233-the-approver-is-shown-the-bytes-that-would-leave-and-that-is-the-whole-of-what-makes-a-model-composed-span-approvable.md) governs content shown for confirmation; [ADR-0238](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0238-a-destination-the-user-chose-may-be-told-what-the-turn-knows-and-the-searching-that-follows-runs-under-a-per-conversation-budget.md) adds a separate trusted-search route.
- Checked against [StepRunner.run, resume, _record, and the resume guards](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/runner.py), [permission policy](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/permissions/policy.py), and [decision and confirmation types](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/core/types.py). Claiming and invocation remain on Execution; a recorded allow does not bypass binding, spend, or invocation checks.

</details>
