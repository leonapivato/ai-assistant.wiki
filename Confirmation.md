[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → [Authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing) → [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) → **Confirmation**

**What is a confirmation, and what is the user approving?**

A **confirmation** is the question presented to the user when a recorded permission decision requires an answer. For an action step, it describes the selected tool, the arguments it would receive, and the policy's reason for asking. Where the call discloses information, it also carries the relevant account, destinations, and content information. The question is generated from the parts and limits it covers, so what the user sees is what gets checked.

It concerns the parts it shows. It is not a general endorsement of the assistant's plan.

## Example

An illustrative confirmation might present:

> Send the trip summary using the connected email account?  
> To: ana@example.com  
> Subject: September camping trip  
> Message: “Here is the trip summary we discussed.”  
> Reason: approval is required before this message is sent.

The interface offers approval and refusal for that recorded question. This is an example of the information to make understandable, not prescribed interface wording or a complete wire object.

## What travels with the question

| Part | Purpose |
| --- | --- |
| Selected tool and description | Explain what would perform the work. |
| Parameters | Show the arguments proposed for that tool. |
| Reason | Explain why policy requires confirmation. |
| Disclosure details, where applicable | Identify the account, canonical destinations, and the content covered by the question. |

The visible question and the durable [Permission decision](https://github.com/leonapivato/ai-assistant/wiki/Permission-decision) are different objects. The client presents the question and relays the answer; it does not manufacture a permission outcome.

## How to interpret an answer

**Approval covers the parts shown.** The answer gives one approval for each part the question showed, and each is spent by its own effect. A changed recipient, payload, tool, or work binding cannot quietly reuse the answer. The hub validates the pending question and applicable binding before recording a resolution.

**No answer means no approval.** Nothing the question covers is invoked. Refusal is recorded through the resolution path when the question is valid; an expired or mismatched answer is not the same as a recorded denial.

**A recorded expiry controls answerability.** If the question has a deadline, its last answerable instant remains fixed. No deadline means no expiry under that lifetime rule; it does not remove the other resume checks.

**The answer is a new activation.** The user's reply arrives like any other input and is linked into the question's [story](https://github.com/leonapivato/ai-assistant/wiki/Stories); it does not resume a paused step. The question stays durable in that story.

Standing authorization requires its own explicit user act under the applicable rules. Ordinary approval of one question must not silently become permission for future calls.

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Permission decision](https://github.com/leonapivato/ai-assistant/wiki/Permission-decision) | The durable question and resolving decision behind the interface. |
| [Stories](https://github.com/leonapivato/ai-assistant/wiki/Stories) | Where a question and its answer live across activations. |

<details>
<summary>Sources and verification</summary>

Design and implementation inspected at [4e150836](https://github.com/leonapivato/ai-assistant/commit/4e150836f0a3b95352d36ce98bd41b123aecfef9), on 2026-09-10. Source review; examples are illustrative.

- [ADR-0042](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0042-the-interface-adapter-contract.md) defines the Confirmation and opaque continuation boundary. [ADR-0059](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0059-a-durable-robust-confirmation-record.md) governs recorded expiry and recovery; the engine's pending-confirmation path issues continuations for recoverable questions.
- [ADR-0178](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0178-a-confirmation-carries-the-egress-it-is-about-and-its-absence-is-the-discriminator.md) carries disclosure details to the interface. [ADR-0233](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0233-the-approver-is-shown-the-bytes-that-would-leave-and-that-is-the-whole-of-what-makes-a-model-composed-span-approvable.md) requires the applicable content to be shown for confirmation; [ADR-0238](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0238-a-destination-the-user-chose-may-be-told-what-the-turn-knows-and-the-searching-that-follows-runs-under-a-per-conversation-budget.md)'s separate search exception does not weaken those confirmation conditions.
- Checked against [Confirmation, ConfirmationEgress, and ContinuationToken](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/core/types.py), [resume guards](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/runner.py), and [engine confirmation handling](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/engine.py). The process-scoped token is distinct from the durable decision identifier.
- Controller direction (owner, 2026-09-27): **Direction, not ratified.** The page moved under Authorizing. The question is generated from its parts and limits; the answer is a new activation linked in the question's story and gives one approval per part shown, each spent by its own effect. This removes the continuation token and the paused step. Kept: no answer means no approval, the hub validates before recording a resolution, and ordinary approval must not silently become permission for future calls. Once ratified this would supersede ADR-0042's continuation boundary, ADR-0059's recovery with a fresh continuation, and [ADR-0148](https://github.com/leonapivato/ai-assistant/blob/82bfcbe0/docs/adr/0148-an-egress-call-is-authorised-as-one-whole-and-nothing-in-it-moves-after-the-ruling.md)'s binding of an approval to one exact call.
- Left open by the direction: how an answer is matched to its question once no token carries it, and whether a question keeps ADR-0059's recorded expiry (kept above as ratified).

</details>
