[Home](https://github.com/leonapivato/ai-assistant/wiki) → [System overview](https://github.com/leonapivato/ai-assistant/wiki/System-overview) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) → [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) → [Web search authorization](https://github.com/leonapivato/ai-assistant/wiki/Web-search-authorization) → **Web search gates**

**What does each search gate check, what happens when it fails, and which parts of the design need reconsideration?**

The [authorization overview](https://github.com/leonapivato/ai-assistant/wiki/Web-search-authorization) follows the whole request. This page opens its individual checks. The first sections describe the current implementation; the final section labels proposed changes separately. Defaults below are code defaults, not a reading of a particular deployment's settings.

## Allow, confirm and deny mean different things from other stops

Only **permission policy** produces these three rulings:

| Ruling | Meaning | What happens next |
| --- | --- | --- |
| `ALLOW` | This exact request has sufficient authorization. | It proceeds to execution checks, spending admission and transport. It can still fail there. |
| `CONFIRM` | A recorded answer from the user is required. | The hub tries to save a pending question. A ruling alone does not guarantee that a question was saved. |
| `DENY` | Policy refuses the request outright. | No search is sent and no approval question is offered for this ruling. Changing policy or making a different request is separate work. |

Other gates have different results: a narrower query supply, no configured search, exhausted allowance, invalid answer, spending refusal, timeout, or unusable results. None is automatically a policy `DENY`. Some happen after the query has already reached the provider.

## How permission policy selects its ruling

The policy is deterministic Python logic over the tool declaration and request binding. It does **not** ask a model to judge the query, inspect whether a medical detail is sensitive, or dynamically increase the risk rating because of the query's wording.

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJx9kl1v2jAUhv_KkXubqCW0sKGpE0sYmsSAfWmqll249jGxCDaznaII-O87AZqgXSx3OcnzPsdvsmfCSmQjpkq7EwV3Ab5nuQG6vvzK2QdbGQk7fI49cicKcPinQh9y9hvi-BGyfc7GpgZhjdKryqEEiaZ-9-xuH0Ph0Be2lARxUaB8n7PjOTpr4MMT-gPMyZJN5k-UeP1sbg-QUvgPszZ2Z0jgQwTWAT-73ObkcNqvb1EpFAH-40s735J86WL-8dPXz60ybZUTUi6q4LXEmDwBTYBSG-QrPPloAYfCOumh8nRYbYD6cHWnmnSqGYWlpaX34tLa7SmAQqUO2hoPW-59x83aHZbXg1PQtAmqnGu28YFTglnBynETLpkv6DydX_vX7_PvPk3u9DyYXgZNmYIbYwMQrlXdmqedeUxtjWezxc-2Kx_qEmEMSpfl6EYKJXAY-eDsGkc3vQHv3_NI2NI6urt_6CfyGlteMIWqLzpMvh0O7wav2PBN_-FOXWPzFsMEkw4TySDpMNWTPckitkG34Vqy0Z6FAjfNzy1R8aoM7BgxXgX7rTaCjYKrMGLVVvKAmebU5-Y8PP4FDUz_5w)

```mermaid
flowchart TD
    Q["Bound web-search request"] --> D{"Any configured deny<br/>threshold reached?"}
    D -->|Yes| N["DENY"]
    D -->|No| C{"Unknown cost, or a confirm<br/>risk/effect threshold reached?"}
    C -->|Yes| P["CONFIRM"]
    C -->|No| E{"Outside-content lineage<br/>or records used in query?"}
    E -->|Yes| L{"Closed-loop<br/>conditions pass?"}
    L -->|No| P
    L -->|Yes| G{"Current standing grant<br/>covers this request?"}
    E -->|No| G
    G -->|No or cannot verify| P
    G -->|Yes| A["ALLOW"]
    style A fill:#dcfce7,stroke:#16a34a,color:#14532d
    style P fill:#fef3c7,stroke:#d97706,color:#78350f
    style N fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
```

This is the policy for a valid **web-search** request. Search always declares off-device disclosure, so it always needs either a covering grant or approval. The generic action policy also allows a request on which no rule fires; this is not that case.

The implementation collects every applicable rule and takes the most restrictive outcome: **deny outranks confirm, which outranks allow**. A grant can satisfy the disclosure requirement only under the conditions below; it does not override the other rules.

| Policy check | Condition and result | Example |
| --- | --- | --- |
| Risk denial | Tool risk at or above `deny_at_risk` → `DENY`. Default: no denial threshold. | Setting the threshold to `LOW` denies web search, whose declaration is `LOW`. A grant cannot change that. |
| Effect denial | Tool reversibility at or above `deny_at_reversibility` → `DENY`. Default: no denial threshold. | A threshold that includes `REVERSIBLE` denies search as declared. |
| Risk confirmation | Tool risk at or above `confirm_at_risk` → `CONFIRM`, unless a denial already wins. Default: `MEDIUM`. | Ordinary web search is `LOW`, so it does not trigger the default risk threshold. |
| Effect confirmation | Reversibility at or above `confirm_at_reversibility` → `CONFIRM`. Default: `IRREVERSIBLE`. | Search is declared `REVERSIBLE`, so it does not trigger the default effect threshold. That label does not mean a disclosed query can be taken back. |
| Unknown cost | No declared per-call cost → `CONFIRM`, even with a grant. | Unset cost is different from an explicitly configured cost of zero. The cost and currency settings are supplied together. |
| Disclosure | Search declares personal data leaving the device → `CONFIRM` unless the grant route below succeeds. | Even a query composed only from the user's own words is a disclosure. |
| Outside-content lineage | Recorded external ancestry in the turn's input adds a confirmation requirement. The closed-loop exception can make a grant usable. | Retrieval brings in a summary derived from a previously fetched page. The final query need not quote that page. |
| Stored-record coverage | A query composed over records cannot use the grant route unless the closed-loop exception holds. This check is separate from external ancestry. | A personal note can trigger coverage even if it has no outside-content ancestry. |
| Grant lookup | Only reached when disclosure is the sole remaining declaration-level ground, and lineage and coverage permit the grant route. A covering grant gives `ALLOW`; missing, expired, revoked, non-covering or unreadable grants leave `CONFIRM`. | Choosing the provider is not a grant. A grant is checked for the particular request, not treated as permission for every tool call. |

For example: a known-cost, low-risk search to a chosen provider, with valid closed-loop footing and a covering grant, is allowed. Change only the cost to unknown and it asks. Change only the deny threshold to include low risk and it is denied. Change only the lineage so that the closed loop fails and it asks, despite the grant.

## Gates before the policy ruling

These checks either decide what enters the query or whether a request can reach policy at all.

| Gate | Pass or selected branch | Failure or other branch |
| --- | --- | --- |
| Read eligibility and wiring | The planner requested search, the operation has a bounded output audience, and a search integration is configured. | No ask means no search attempt. An unbounded output audience does not service reads. Missing integration is `not_configured`, not a permission denial. |
| Evidence capacity | At least one slot remains in the servicing's shared budget of ten new records. | No query is composed when no slot remains (`no_budget`). In the current order, search follows only the one-record file read, so this guard ordinarily has room. |
| Conversation allowance | Atomic admission increments the conversation count before composition. Default: eight attempts; configurable from zero to 64. | Zero disables searches; reaching the bound stops another attempt (`not_admitted`). A parked, refused or failed admitted attempt is not refunded. Approval does not take a second attempt. |
| Destination trust | A recorded owner choice allows eligible records into query composition. | Without that choice, composition receives only this turn's user words. This narrows inputs; it is not itself a `DENY` or `CONFIRM` ruling. |
| Eligible record population | Selected retrieval/history records and results minted by this turn's searches at chosen destinations may be supplied. | Fresh file or fetched-page records are not directly supplied by this route merely because the turn read them. They can still affect lineage. |
| Placement and Tier 0 | On a chosen destination, eligible records are not filtered by owner-only placement. Tier 0 values are outside the query supply. | Placement is not a per-record “keep out of search” control here. There is no text scan at this gate that recognizes arbitrary secrets; the integration's authentication credential is handled separately. |
| Query composition | One model call returns a valid, nonblank query within the configured limit, default 256 characters. | `declined`: the model says no search is needed; `unavailable`: the model call failed; `malformed`: no usable query; `too_long`: over the bound. No repair round or silent truncation. |
| Request binding | The declaration, parameters, connected account, account identity and described destination/payload form a valid binding. | Binding failure stops the request before policy can authorize a send. It is not repaired by asking the user to approve unspecified or changed parameters. |
| Decision recording | The policy ruling is durably recorded before it is acted on. | An unrecorded ruling cannot authorize the call. Failure to record stops this path (`ruling_unavailable`). |

Query composition can itself use a configured model provider. These gates describe authorization of the **search-provider request**, not every network call the assistant makes.

### The closed-loop gate and its one-way flag

The exception requires an admitted attempt, a destination still chosen when the request is built, an intact conversation flag, and a passing current-record check. For each record in view, the current-record check accepts no recorded external ancestry, a result minted by this turn's chosen search, or an episode of this same conversation whose past is accounted for by the flag.

A disqualifying record lowers the flag permanently for that conversation. This can happen during input assembly **before planning and even on a turn that never searches**. An externally derived record retrieved from another conversation fails the current check regardless of whether its original source was a chosen provider. That explains [#2212](https://github.com/leonapivato/ai-assistant/issues/2212): starting a new conversation does not ensure an intact flag.

The check reads provenance and membership, not whether a result contains malicious instructions. Passing it does not prove that the next query contains nothing new to the provider or that the query serves the user's goal.

## Gates between confirmation and dispatch

Saving and answering a question are separate from the initial policy ruling.

| Gate | Pass | Failure or competing outcome |
| --- | --- | --- |
| Save the question | The durable store accepts the exact parameters, saved goal and plan. | One open read question per conversation is the limit. If occupied or saving fails, this second read is not queued and has no new question. The conversation can still continue. |
| Handle, lifetime and prior settlement | The token identifies an open, unexpired question. | Unknown handles are refused. Expiry returns `expired`. A retained token for an already answered or cancelled park returns `already_settled`; no duplicate send. |
| Availability | The conversation still exists and search is available; the configured search allowance is not zero. | `unavailable_now`. The original attempt was already charged; this check does not draw another allowance. |
| Recorded operation and binding | The original confirmation is still valid and unresolved; the saved parameters, declaration and newly derived binding match it. | `operation_changed`, with no dispatch. A failure before settlement leaves the question open. |
| One answer wins | Atomic settlement claims the question before recording its resolution. | A concurrent or duplicate answer loses and does not dispatch. A later recording failure can leave the question spent without a send. |
| Resolve the answer | A valid no records `DENY`; a valid yes can record `ALLOW` for this exact request. | A current outright policy denial still defeats yes (`authority_changed`). Legacy decisions missing required origin/coverage facts cannot be approved. |

**An exact approval can satisfy confirmation grounds that a grant cannot**, including unknown cost, external lineage, stored-record use and confirmation thresholds. It cannot override an outright denial. After it has passed validation, a no requires no discretion from the model: it resolves to denial.

**Current defect:** binding reconstruction resets `closed_loop` to false. A question originally bound with it true therefore fails equality on both yes and no, returning `operation_changed` and remaining open. Withdrawal uses a separate cancellation path and still works. [#2232](https://github.com/leonapivato/ai-assistant/issues/2232).

Withdrawing an open question sends nothing and records cancellation rather than permission denial. Cancelling an already dispatched read interrupts the running task where reachable; it does not assert that the query never left. Pending questions survive restart. A crash after settlement does not reopen the question or automatically retry the search.

## Gates at execution and on the response

| Gate | Pass | Failure or limit |
| --- | --- | --- |
| Final call authority | Revalidate the call, compare its declaration with the registered original, and check that the recorded decision authorizes the exact request. | Mismatch refuses execution before spend admission, credential access or a channel. |
| Spend admission | With a configured daily/monthly ceiling, accounted costs plus outstanding reservations plus this call's contribution fit every applicable ceiling. Equality with the ceiling is allowed. | A projected overrun or an undetermined amount returns `spend_refused`. Approval does not override it. Without any ceiling this gate admits without checking totals. |
| Cost uncertainty | Where configured, an unknown-cost allowance can provide the spend calculation's contribution. | Without a usable contribution, currency or measurable totals, a bounded gate refuses. A numeric allowance does not turn an unknown-cost declaration into known cost for permission policy. |
| Invocation claim | A durable claim consumes the authorization before running the operation; completion records its outcome. | The call cannot run merely because permission was granted if its required claim cannot be made. Recording faults are not silently retried as a new search. |
| Account, credential and destination | The transport checks the bound account and identity, obtains its credential, checks for account changes and opens only the configured HTTPS origin. | Missing/changed account or credential prevents a send. A pin mismatch refuses. Redirects are not followed to another destination. |
| Search deadline | Revalidation, spend admission, credentials, transport, response and transcription share one window; default 30 seconds. | Expiry gives `deadline_expired`; external cancellation propagates with its accounting. Ledger appends are outside this deadline, so it is not an unconditional wall-clock bound on the whole user interaction. |
| Response size and framing | A valid HTTPS response fits the byte bound; default 1 MiB. | Oversize gives `response_too_large`; transport/framing errors or a refused redirect give `transport_failed`. These can happen after disclosure. |
| Provider status, shape and time | Successful status, documented response shape, and a valid provider-declared instant. | Bad status/shape gives `provider_refused`; absent or invalid declared time gives `unattested`. A timestamp establishes recorded timing, not truth of the result. |
| Result content and count | Usable results are transcribed in provider order: at most three records by default and at most 2,048 characters per result. | Unusable or overlong individual results are skipped. No usable results gives `no_result`. Result count is capped, not a request for another page. |
| Evidence admission | Returned records are deduplicated and admitted within the shared new-record budget. | Excess records do not enter the turn. Truncation is not permission denial and does not undo the search. |

Spend admission reserves amounts atomically within the shared in-process gate; parallel work must use that same gate. The spending ceiling here covers these outward tool invocations, **not the query composer's model-call charges**. A successful send also does not guarantee a successful final answer: reply composition is a later operation.

## Design problems and proposed changes

**The following are review proposals, not current behavior or accepted amendments.** The active policy decision is [#2248](https://github.com/leonapivato/ai-assistant/issues/2248). The authorization overview continues to describe the existing rules.

| Problem | Proposed change | Consequence to decide explicitly |
| --- | --- | --- |
| A closed-loop question can never accept its answer. | Preserve the original closed-loop fact as part of the approved request when rebinding, while retaining checks on the actual query, destination, account and authority. Amend the conflicting contract and test yes, no, restart and changed-account cases. | This repairs the approval mechanism; it does not itself grant more automatic-search permission. |
| Normal research and unrelated retrieved history can repeatedly force approval. | Let an explicit standing permission for contextual search at a chosen provider cover both outside-content lineage and stored-record use, without requiring the conversation's clean-history condition. Keep unchosen-provider behavior and other policy grounds intact. | This grants more autonomy. Outside content may influence which eligible personal details appear in an automatic query. Choosing a destination alone is not enough; the standing permission must clearly authorize that scope. |
| An unsent, refused or parked attempt consumes the same allowance as a provider call. | Separate a bounded preparation-attempt budget from a provider-dispatch allowance. Reserve dispatch capacity atomically when a call is ready to run; do not refund after it may have been sent. | A pending approval may find dispatch capacity unavailable later, which must be explained. Preparation still needs a bound so repeated composition is not free or unlimited. |
| One pending question prevents another read from being saved; independent reads remain sequential. | In the later scheduler work, use one durable identity and approval state per read, bounded parallel dispatch, explicit dependencies and shared budgets. Pending questions should occupy no execution slot. | Requires decisions about input snapshots, partial results, ordering and restart behavior. It is larger than the approval repair. |
| Owner-only placement does not exclude a personal record from a chosen provider's query. | Keep the present audience meaning clear. If the owner also wants records that may never go to search providers, define a separate enforceable local-only restriction. | This is an optional new data-policy decision, not something the current placement field guarantees. |
| “Allowed”, “sent”, “returned records” and “answered” are easy to confuse. | Explain the actual stopped gate consistently on each interface, and keep permission, execution and result outcomes distinct. Describe the exact scope of time and money limits. | Better explanations do not require weakening any gate. A timeout or unusable response must not be presented as evidence that nothing was disclosed. |

The proposed simplification of automatic permission would read: **chosen provider + explicit contextual-search grant + other policy grounds satisfied**, followed by the unchanged authority, budget and transport checks. It would change both the lineage and coverage exceptions; merely removing one condition while leaving the other gate tied to the old flag would not deliver the intended behavior.

A more restrictive alternative is to withhold older externally derived records from query input instead of letting their retrieval close the conversation's loop. That preserves more of the existing posture, but makes useful remembered research unavailable to query composition. Simply ignoring those records for lineage while continuing to send queries composed over them would be a different, broader relaxation.

Neither approach establishes that retrieved content is trustworthy. For example, a search result could steer the assistant to include a personal note in the next query to the chosen provider. A fixed destination and spending limit contain where and how much the assistant can send; they do not prove that the query is relevant. The choice is how much autonomous contextual searching the standing permission should cover.

The recommended sequence is to repair answerability first, decide the automatic-permission scope next, and implement budget and scheduling changes as separate work. Keeping exact-query approval, account/destination binding, spending admission, deadlines and response bounds remains useful under either policy choice.

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) | How authorization and recorded decisions work for actions generally. |
| [Supplied evidence](https://github.com/leonapivato/ai-assistant/wiki/Supplied-evidence) | How returned records inform a turn. |

<details>
<summary>Sources and verification</summary>

Implementation inspected directly at [7fbc7eac](https://github.com/leonapivato/ai-assistant/commit/7fbc7eac), confirmed as remote main on 2026-09-11. The executable branches and settings below were read for this page; prior conversation summaries were not used as implementation evidence. The focused policy, composer, closed-loop and parked-read suites passed 304 tests. This is not a new production acceptance run or a reading of live deployment configuration.

- [Policy rules, grant eligibility and answer resolution](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/src/ai_assistant/permissions/policy.py): `ThresholdActionPolicy.decide`, `_only_the_disclosure_floor`, `_covering`, `resolve`.
- [Read eligibility](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/src/ai_assistant/orchestration/loop.py), [search servicing and supply](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/src/ai_assistant/orchestration/reads.py), [lineage and coverage](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/src/ai_assistant/orchestration/origin.py), [query composer](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/src/ai_assistant/planning/composer.py).
- [Parked-read operations](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/src/ai_assistant/orchestration/parked_reads.py), [binding reconstruction](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/src/ai_assistant/tools/egress_binder.py), [outcome types](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/src/ai_assistant/core/types.py).
- [Settings and defaults](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/src/ai_assistant/core/config.py), [composition wiring](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/src/ai_assistant/app/composition.py), [spend admission and reservations](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/src/ai_assistant/permissions/audit.py), [cost contributions](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/src/ai_assistant/permissions/spend.py).
- [Search execution and result parsing](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/src/ai_assistant/tools/web_search.py), [transport](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/src/ai_assistant/tools/egress.py), [invocation claim and completion](https://github.com/leonapivato/ai-assistant/blob/7fbc7eac/src/ai_assistant/tools/consume.py).
- Governing decisions: ADR-0021 (policy), ADR-0181 (external lineage), ADR-0193 (grants), ADR-0194 (spend), ADR-0231 (search), ADR-0233 (coverage), ADR-0236 (declared cost), ADR-0238 (closed loop and allowance), ADR-0241 (deadline), ADR-0244 (parked reads), ADR-0246 (placement). Their amendments are reflected in the source above; this page does not amend them. See the linked [overview's sources](https://github.com/leonapivato/ai-assistant/wiki/Web-search-authorization).
- Tests run: `tests/permissions/test_action_policy.py`, `tests/planning/test_composer.py`, `tests/orchestration/test_closed_loop.py`, `tests/orchestration/test_engine_parked_reads.py`.

</details>
