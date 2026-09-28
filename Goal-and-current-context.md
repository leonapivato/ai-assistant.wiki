[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) → [Planner inputs](https://github.com/leonapivato/ai-assistant/wiki/Planner-inputs) → **Goal and current context**

**How does current context guide planning?**

**Current context** is a structured snapshot assembled from the clock and configured source readers, independently of the user's message. The planner receives it with its other inputs and interprets the request using the supplied information. In the design, the activation's [stories](https://github.com/leonapivato/ai-assistant/wiki/Stories) replace the goal record as what planning pursues.

## What current context contains

`CurrentContext` has six top-level fields:

| Field | Contents and source |
| --- | --- |
| `now` | The reference instant, read from the clock. |
| `time_of_day` | Morning, afternoon, evening, or night, calculated from the local hour in the configured timezone. |
| `is_weekend` | Whether the local day is Saturday or Sunday. |
| `within_working_hours` | Whether the local hour is inside the configured working-hours range. This field checks the hour; the weekend flag is separate. |
| `calendar` | An optional reading: the number of events in progress, the next event's start time within the examined window, and the window's end. |
| `email` | An optional reading: the number of qualifying messages parsed from the local mail store during the examined window, and the window's start. This is not a claim about all mail received by an account. |

Each calendar or email reading also identifies its source and when the system read it, plus the source's own reference timestamp if one was supplied. These readings contain structured counts and times; event descriptions and email bodies are not fields of this context.

The assembler receives no goal or message. Once per activation it runs its configured sources concurrently, combines their distinct fields, and validates the result. No model constructs this object. Calendar and email readers require a live grant; configured and authorized readers run during this assembly regardless of the request's topic. Missing or failed optional readings leave their fields absent. Every planning round in the activation uses the same context snapshot.

The configured readers each accept one local file: one calendar `.ics` file and one email `mbox` store, each potentially holding many entries. There is one context field per kind, not a collection of accounts. Two sources contributing the same field are rejected as a wiring error; the assembler has no policy for combining multiple calendar or email sources.

## Example

For “Reserve our usual campsite for next weekend,” the context's reference date helps the planner interpret “next weekend.” Identifying “our usual campsite” may require conversation or retrieved records from [Supplied evidence](https://github.com/leonapivato/ai-assistant/wiki/Supplied-evidence). Episodes are not part of `CurrentContext`.

Changing the request to “Explain Python dictionaries” does not change which context sources the assembler consults. The planner decides which supplied facts matter.

## How to interpret them

Source context is presented as the source's report, distinguishable from the hub's own temporal values. It does not turn an external report into a user instruction.

An absent optional context reading carries no explanation for its absence. For example, missing calendar context does not establish that a calendar is disconnected, unconfigured, empty, or inaccessible. The planner should not invent one of those diagnoses.

Current context, retrieved evidence, advertised capabilities, and shown files remain separate inputs. A context field describes the situation; it does not register a tool or authorize a read.

The hub passes current context into the planner. The planner adapter renders its fields into the model's request message, with source readings attributed as reports. The model uses those facts alongside its other inputs to propose a plan or request further information. Whether context should be supplied automatically or requested as needed, and how understanding the request differs from readiness to execute, are open design questions tracked in [#2251](https://github.com/leonapivato/ai-assistant/issues/2251).

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Supplied evidence](https://github.com/leonapivato/ai-assistant/wiki/Supplied-evidence) | Conversation and records that can fill in what the request leaves unstated. |
| [Action plan](https://github.com/leonapivato/ai-assistant/wiki/Action-plan) | The plan planning proposes. |

<details>
<summary>Sources and verification</summary>

Implementation inspected at [7fbc7eac](https://github.com/leonapivato/ai-assistant/commit/7fbc7eacb74b564c7ca1d91a90787da79916824d), on 2026-09-11. Source review; examples are illustrative. The conversational construction is distinguished from the broader goal model; the linked design-review issue does not amend an ADR.

- Controller direction (owner, 2026-09-27): **Direction, not ratified.** Stories replace goals in the design, so the page body keeps only current context; "turn" is now "activation" and a revision is a later planning round. Once ratified this would supersede ADR-0014's goal as the planner's objective input, the conversational goal construction below, and ADR-0228's single revision.
- Left open by the direction: how the planner's objective input is formed from understanding and stories, and whether context is supplied automatically or read as needed ([#2251](https://github.com/leonapivato/ai-assistant/issues/2251), still cited in the body). The design-review gap on goal management is [#1564](https://github.com/leonapivato/ai-assistant/issues/1564#issuecomment-5642100866).
- The goal as built: in the conversational flow its statement is the user's latest message with whitespace trimmed; the hub creates a new goal ID per request, status `ACTIVE`, source user asserted, deadline unset, with no extraction step; the initial plan and a revision share it, and a later request creates a new goal. A goal's existence or status grants no permission, and a produced plan does not establish that it was achieved. **Built** (sources below).
- [ADR-0014](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0014-planning-model.md) defines goals and their relationship to plans. [ADR-0008](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0008-context-model.md) defines current context, with source-facet rules expanded by [ADR-0096](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0096-a-context-facet-carries-its-source-and-its-two-instants.md) and the absence semantics retained by [ADR-0097](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0097-a-grant-is-a-recorded-user-act-on-a-source-and-revoking-it-is-prospective.md).
- [LearningLoop._goal_from](https://github.com/leonapivato/ai-assistant/blob/7fbc7eacb74b564c7ca1d91a90787da79916824d/src/ai_assistant/orchestration/loop.py#L2171) copies the utterance and creates its identity and provenance. [Goal defaults](https://github.com/leonapivato/ai-assistant/blob/7fbc7eacb74b564c7ca1d91a90787da79916824d/src/ai_assistant/core/types.py#L5648) supply status and deadline. The turn assembles context once and retains it for a planning revision.
- [CurrentContext](https://github.com/leonapivato/ai-assistant/blob/7fbc7eacb74b564c7ca1d91a90787da79916824d/src/ai_assistant/core/types.py#L5042), [clock and granted sources](https://github.com/leonapivato/ai-assistant/blob/7fbc7eacb74b564c7ca1d91a90787da79916824d/src/ai_assistant/context/sources.py), and [context assembly](https://github.com/leonapivato/ai-assistant/blob/7fbc7eacb74b564c7ca1d91a90787da79916824d/src/ai_assistant/context/provider.py#L224) define the fields, deterministic construction, optional-source behavior, and collision rejection. [Application wiring](https://github.com/leonapivato/ai-assistant/blob/7fbc7eacb74b564c7ca1d91a90787da79916824d/src/ai_assistant/app/composition.py#L1120) and the reader builders configure one source of each kind.
- [Planner request and facet rendering](https://github.com/leonapivato/ai-assistant/blob/7fbc7eacb74b564c7ca1d91a90787da79916824d/src/ai_assistant/planning/planner.py#L1846) distinguish temporal values and source reports. The optional email facet follows ADR-0140 as recorded on CurrentContext; this page does not prescribe a new context field or relative-date parsing contract.

</details>
