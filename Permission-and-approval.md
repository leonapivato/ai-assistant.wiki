[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → [Authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) → **Permission and approval**

**How is a selected call allowed, refused, or asked about first?**

This process starts after [Tool selection](https://github.com/leonapivato/ai-assistant/wiki/Tool-selection) has chosen a tool for an action step. The hub prepares the complete call, obtains a policy ruling, and records the decision before anything is invoked. When the ruling needs the user's answer, authorizing sends processing back to planning to ask, and the answer is a new activation linked in the same [story](https://github.com/leonapivato/ai-assistant/wiki/Stories).

This page covers acts. Reads are actions too and are checked in authorizing under their own source rules, on [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) and [Web search authorization](https://github.com/leonapivato/ai-assistant/wiki/Web-search-authorization).

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eNqtVU1PGzEQ_Suj5Zo00ABpo4oqH4dyKJQAKojtYfDOJla89tb2JkoJ_71j75IPpPaAyCFaeWfevHkzz_uUCJNR0ockV2YpZmg93IxTDfw7f0iTa1IkPGXgjVFfHm3nDHUGpUKt-RDttCpIe5cmv6DdPoMhp_ywVKIl8DMCYYpSkecHVHX6UHI-6hVk0gllXGWJk-uCw4gxDhhGScExJGRGLiZOSBgbUjOwhBk8opjHACeN3kCMI8TlU5rU8UzSVJ5p0Nc0ea5jLkPMeqC44TXccbVLze3BQHipp7HWSKEsYimpF2ZOgJWfGSv_MFzoZFOuhhqTXq3h4uGlKBPMK4d1w2MD2vgG6FXiyOhc2mINV5w7DA0xjyguMwnP6OYR5Ia1_F2R89wruJlZOpDeAevM_4GnkoWMY6jhr6IMA0a9dWQ5wi3Jun49QNC0BORuFxjxpI6zct7Y1QZhEBFGLOQgJkOBXszIxdAXKq3NRsRhszKMgisHS-lnUse34c1rnrEFvZ3IKKpxYdZwy5QvuO-ytGbxXwXrnHtya5hsN8aSM2rR0Kzb_vf2xODK7-7PJLZ9v7s_26gt4fu9Fdo9a3Yh1fWhYFZzOIc0mXlfun6nM2VpqscPvJIdRUZjGcZgOijb6Jxk-bTvLOVcdm7YcW0X_RcZMsY3s2xspYUNtgquBMl6NjZNk92y47eU_UG2kC6Yqr11FwP9nKEHZDUaWcpN3MaFgZdHqd0-jcv3pPGdMJrD5IBB_hZX16tWnKyo7bRf_eot1Rtjot_rPkhfBT85onqdG2PtV5y8Z79h5Lizg-Fu4YrhcghGenHiPoO7tzCo779YlNvn54qij2srvb4A63LOrxSxxLlUqn-QU94VvZbzlo3aP8g-93qHpy1hlLH9g96n7slhvpt216RlIhe0TTs6xe4xvqQdHZ90P2apTlqQFKwRyoy_Vk8JkyridyujHCvlk2cOYJbmeqUFn3tbEZ9UZYaexhKnFovm-Pkvo0phOg)

```mermaid
flowchart TD
    I["Selected tool<br/>and planned arguments"] --> B["Prepare the complete call<br/>Bind any disclosure"]
    B --> D["Policy decides<br/>Record and read back decision"]
    D --> O{"Recorded outcome?"}
    O -->|Allow| X["On to Acting<br/>Claim and invoke authorized call"]
    O -->|Deny| N["Record refusal<br/>Do not invoke"]
    O -->|Confirm| Q["Back to planning to ask<br/>The question shows its parts and limits"]
    Q --> A["User answers:<br/>a new activation in the story"]
    A --> C{"Answer matches the question,<br/>and the call stays within<br/>the parts and limits shown?"}
    C -->|No| U["No approval<br/>Do not invoke"]
    C -->|Yes| R["Policy resolves the answer<br/>Record and read back resolution"]
    R --> Y{"Recorded resolution?"}
    Y -->|Allow| X
    Y -->|Deny| N

    click I "https://github.com/leonapivato/ai-assistant/wiki/Tool-selection" "How the concrete tool is selected"
    click D "https://github.com/leonapivato/ai-assistant/wiki/Permission-decision" "What a recorded permission decision contains"
    click O "https://github.com/leonapivato/ai-assistant/wiki/Permission-decision" "Meaning of allow, deny, and confirm"
    click Q "https://github.com/leonapivato/ai-assistant/wiki/Confirmation" "What the user sees and answers"
    click R "https://github.com/leonapivato/ai-assistant/wiki/Permission-decision" "How a resolution refers to its question"
    click X "https://github.com/leonapivato/ai-assistant/wiki/Acting" "Continue with the authorized call"
    style Q fill:#fef3c7,stroke:#d97706,color:#78350f
    style X fill:#dcfce7,stroke:#16a34a,color:#14532d
```

Read downward. The answer is a new activation linked in the story. It approves each part the question showed, and each approval is spent by its own effect. While the question is unanswered, nothing it covers is invoked. A call that cannot be bound, or a decision that cannot be recorded and read back faithfully, stops before invocation.

## How it works

**Prepare what would actually run.** The selected tool and the plan's arguments form the request. If information would leave the hub, the call also binds the relevant account, destinations, and payload. A decision about a vague intent such as “send an email” cannot authorize a different concrete message.

**Use the recorded decision.** Policy returns a ruling; orchestration binds it to the request, records it, and reads it back. [Permission decision](https://github.com/leonapivato/ai-assistant/wiki/Permission-decision) explains the distinction. Allow, deny, and confirm are all recorded. Permission to proceed is still not a successful execution result.

**Ask on confirm.** Authorizing sends processing back to planning, which asks the user with a [Confirmation](https://github.com/leonapivato/ai-assistant/wiki/Confirmation) generated from the parts and limits it covers. The question lives in its story. The system supplies no default approval when the user is absent. A policy denial takes the refusal path without asking the user.

**Check the answer before resolving it.** The answer must concern the recorded question, and the call must stay within the parts and limits it showed. Any recorded expiry applies. Disclosure details must still match what was approved. A stale or mismatched answer cannot be turned into authority for different work.

**Record the resolution too.** Policy resolves the valid answer, and the resulting decision names the question it resolves. An allowing resolution continues to [acting](https://github.com/leonapivato/ai-assistant/wiki/Acting); a denying resolution records refusal. An approving answer is not a route around the checks that still apply.

The “no approval” exit is distinct from a recorded denial: it records no new resolving decision. Refusal never causes the hub to try the next tool candidate.

## Example

The assistant proposes emailing a trip summary to Ana. Selection chooses an email tool. The complete call identifies the sending account, Ana's address, and the message content.

If policy requires confirmation, the client shows that call and the reason for asking. Approving it can release the same message to the same recipient after the checks. Adding another recipient or changing the message requires authority for the changed call. If the user refuses, the message is not sent and the refusal stays in the record.

## Explore deeper

| Page | What you’ll understand |
| --- | --- |
| [Permission decision](https://github.com/leonapivato/ai-assistant/wiki/Permission-decision) | Definition and example of the recorded ruling and the call it covers. |
| [Confirmation](https://github.com/leonapivato/ai-assistant/wiki/Confirmation) | Definition and example of the question presented to the user. |

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Tool selection](https://github.com/leonapivato/ai-assistant/wiki/Tool-selection) | How the tool is chosen before permission is considered. |
| [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) | The source rules that apply when reads are authorized and run. |
| [Stories](https://github.com/leonapivato/ai-assistant/wiki/Stories) | Where a question and its answer live. |

<details>
<summary>Sources and verification</summary>

Design and implementation inspected at [4e150836](https://github.com/leonapivato/ai-assistant/commit/4e150836f0a3b95352d36ce98bd41b123aecfef9), on 2026-09-10. Source review; examples are illustrative.

- [ADR-0021](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0021-permission-decisions-and-the-audit-trail.md) and [ADR-0037](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0037-joining-selection-permission-and-execution.md) §§2–5 establish ruling, recording, and resumption. [ADR-0041](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0041-a-refusal-is-recorded-in-one-transition.md) preserves direct denial without a confirmation pause; [ADR-0059](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0059-a-durable-robust-confirmation-record.md) supplies the durable expiry and recovery rules.
- [ADR-0148](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0148-an-egress-call-is-authorised-as-one-whole-and-nothing-in-it-moves-after-the-ruling.md) binds authorization to the complete disclosure call. Its recorded supersessions by [ADR-0192](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0192-an-authorisation-is-spent-by-the-act-it-authorises-and-the-trail-gains-an-invocation-row.md) and the search decisions do not make this action-step map a universal web-search flow. [ADR-0233](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0233-the-approver-is-shown-the-bytes-that-would-leave-and-that-is-the-whole-of-what-makes-a-model-composed-span-approvable.md) governs content shown for confirmation; [ADR-0238](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0238-a-destination-the-user-chose-may-be-told-what-the-turn-knows-and-the-searching-that-follows-runs-under-a-per-conversation-budget.md) adds a separate trusted-search route.
- Checked against [StepRunner.run, resume, _record, and the resume guards](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/runner.py), [permission policy](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/permissions/policy.py), and [decision and confirmation types](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/core/types.py). Claiming and invocation are acting's; a recorded allow does not bypass binding, spend, or invocation checks.
- Controller direction (owner, 2026-09-27): **Direction, not ratified.** The page moved under Authorizing. A confirm sends processing back to planning to ask; the question is generated from its parts and limits and lives in its story; the answer is a new activation that gives one approval per part shown, each spent by its own effect; "Execution" is now acting. This replaces "the answer path resumes the recorded call", the paused step and the resumability check. Kept: a deny asks no question, no default approval when the user is absent, and the decision recorded and read back before invocation. Once ratified this would supersede ADR-0037 §§2–5's resumption, [ADR-0148](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0148-an-egress-call-is-authorised-as-one-whole-and-nothing-in-it-moves-after-the-ruling.md)'s binding of an approval to one exact call, and ADR-0059's recovery of a paused confirmation.
- Left open by the direction: how authorizing computes the story's current approvals and checks limits shared across parts, and whether a question expires; the page keeps ADR-0059's recorded expiry.

</details>
