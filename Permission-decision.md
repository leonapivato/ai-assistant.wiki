[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → [Authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) → [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) → **Permission decision**

**What does a permission decision record?**

A **permission decision** binds a policy ruling to a particular proposed call. It records the selected tool declaration, a fingerprint of the arguments, the decision time, and the relevant work and disclosure references. The system calls it `PermissionDecision`.

The policy's **ruling** answers “allow, deny, or ask?” and gives a reason. Orchestration creates the decision that records what that ruling concerns. These are separate objects so policy cannot silently replace the tool or arguments it was asked to judge.

## Example

For an illustrative email step, the record could be read as:

| Part | Example meaning |
| --- | --- |
| Decision identity | `decision-email-1` |
| Work | The trip-summary step in its execution. |
| Subject | The selected email tool and a fingerprint of its exact arguments. |
| Disclosure | The bound sending account, recipient set, and payload details. |
| Ruling | `CONFIRM`: ask the user before sending this message. |
| Time and expiry | When the question was recorded, and its last answerable instant if a lifetime was set. |

This is a readable account of a decision, not a complete serialized record. It contains no claim that the email was sent.

## Outcomes and resolution

| Ruling | What it establishes |
| --- | --- |
| `ALLOW` | This call may proceed under the recorded authority and remaining execution checks. |
| `DENY` | This call is refused. The hub records the refusal without invoking it. |
| `CONFIRM` | The hub must ask; no permission to invoke has yet been granted. |

When the user answers a valid question, the answer arrives as a new activation linked in the question's story, and the hub records another decision. Its `resolves` field refers to the original confirming decision. The question remains in history rather than being edited into an approval.

The argument fingerprint, `parameters_digest`, identifies the arguments without storing a second full copy in that field. It is not a description a person can judge; the [Confirmation](https://github.com/leonapivato/ai-assistant/wiki/Confirmation) presents the proposed arguments and applicable disclosure details.

A recorded allow and a standing grant are different things. A grant can be an input to policy when the applicable rules permit it; the decision records the ruling for this call. A previous allow is not blanket permission to change the call or repeat its external effect. Invocation claims and results establish what was attempted and what happened.

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Confirmation](https://github.com/leonapivato/ai-assistant/wiki/Confirmation) | What is shown to the user when the ruling asks for an answer. |
| [Action plan](https://github.com/leonapivato/ai-assistant/wiki/Action-plan) | Why the proposal remains separate from authorization and results. |

<details>
<summary>Sources and verification</summary>

Design and implementation inspected at [4e150836](https://github.com/leonapivato/ai-assistant/commit/4e150836f0a3b95352d36ce98bd41b123aecfef9), on 2026-09-10. Source review; examples are illustrative.

- [ADR-0021](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0021-permission-decisions-and-the-audit-trail.md) separates PermissionRuling from PermissionDecision. [ADR-0037](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0037-joining-selection-permission-and-execution.md) §§2–4 requires faithful read-back and records a resolution separately; [ADR-0059](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0059-a-durable-robust-confirmation-record.md) fixes expiry on the question.
- [ADR-0148](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0148-an-egress-call-is-authorised-as-one-whole-and-nothing-in-it-moves-after-the-ruling.md) adds disclosure binding; [ADR-0192](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0192-an-authorisation-is-spent-by-the-act-it-authorises-and-the-trail-gains-an-invocation-row.md) adds execution binding and invocation accounting; [ADR-0193](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0193-a-standing-recipient-grant-is-a-user-act-on-a-canonical-destination-set-and-never-covers-a-call-planned-over-external-content.md) defines the standing recipient-grant route. These additions must be read with the original decision contract.
- Checked against [PermissionRuling, PermissionDecision, and ActionRequest](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/core/types.py) and [StepRunner._record and resume](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/runner.py). The example deliberately omits full tool and disclosure serialization.
- Controller direction (owner, 2026-09-27): **Direction, not ratified.** The page moved under Authorizing; the user's answer is a new activation linked in the question's story rather than a resumed step. The decision record itself is unchanged. Once ratified this would supersede ADR-0037's resumption path (§§2–5) and [ADR-0148](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0148-an-egress-call-is-authorised-as-one-whole-and-nothing-in-it-moves-after-the-ruling.md)'s binding of an approval to one exact call, in favour of one approval per part shown.
- Left open by the direction: how a decision records a question's parts and shared limits, which the example's single-call subject does not show.

</details>
