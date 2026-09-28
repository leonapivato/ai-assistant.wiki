[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → [Acting](https://github.com/leonapivato/ai-assistant/wiki/Acting) → **Tool selection**

**How does a proposed step become a choice of one concrete tool?**

Tool selection resolves the step's capability, finds tools that advertise it, checks whether they accept the proposed arguments, and ranks the eligible candidates. It selects a tool only when one candidate ranks ahead of every other. The selected tool then goes to the permission check in [authorizing](https://github.com/leonapivato/ai-assistant/wiki/Authorizing).

## The map

[Open a larger diagram view (Mermaid Live)](https://mermaid.live/view#pako:eJydVMtu2zAQ_JUFc-jFqpGHE8AoUhhOguaSGnGSorB6WJErizBFEiTl1LDz7wWpWHIM9JKbIczMzs4svWXcCGJjVirzyit0AZ5ucg0AcL_I2cwZazwJ8IHst8INr6dosZBKhg2gFmDRYU2BnM_ZH8iya5gucvZI3qg1Ae_BGmtKAndSC0CxJhekl3oJwRgV2e3UaRKZbHM20ZtWQFGL-Z6ztxY0iaDdg9nBQ5pmjQugzQd4p9iCf5PfwcsiZ9OK-AoIeQUctZACA33xyRq6ZVOTDuB5RTV2Ci9J4XaNqsEgjYYSpfI7uOuHS71GJY_y-A-bm9oqCtHQbbfnuxMPyDnZkPyEimDv6WD72277u8MPacPHaAn1CkjJpYxZ9NJJs9iAIK7QkQDrjI01UG_2McX_vM3ZT01QkA-9QO_gOQ18kiSOIH4HT30oWBdy2ZjGHxxCN-m5Nz1f5GxOiniAUGH4WN88OZrF5owOUjex3rTKjFwtvY-RxlNEa51ZY8tsuVxJvoJ7yFkVgvXj4XApQ9UUX7mph4qMRivXGMwQZYbeSx9Qh-GrXMnhhMeuMqtQ5wxydkOl1DLsh9FfjCWCKQE1YAJDCz4cPf3U6PfHQSLrc8viA_LJyq-YEXag41fmoaZjH7PP-OjzzVCLrM8XcvbDvEI8T59qSyaUAkec5DoeMdi-HEFcxh97Sz5sFMEcSqnU-EQUhCUNfHBmReOTs9HlORUDbpRx45PTq7PR6OKQNtvTeMnpqqOdXuL5BXa0i9H5mWADVpOrUQo23rJQUR3_6ASV2KjA3gYMm2DmG83ZOLiGBqyx8YZvJC4d1u3Ht3_MDMCA)

```mermaid
flowchart TD
    I["Proposed step<br/>Capability and parameters"] --> C["Resolve capability name<br/>Find advertising tools"]
    C --> A{"Any capable tools?"}
    A -->|No| N["Report no capable tool"]
    A -->|Yes| V["Check each candidate's<br/>argument schema"]
    V -->|Evaluation fails| F["Report invalid parameters"]
    V -->|Evaluation completes| E{"Any candidates accept<br/>the arguments?"}
    E -->|No| F
    E -->|Yes| R["Rank eligible candidates<br/>by declared properties"]
    R --> U{"One best candidate?"}
    U -->|Tied best candidates| T["Report ambiguous capability"]
    U -->|Yes| S["Select that tool"]
    S --> P["Continue to<br/>Permission and approval"]

    click I "https://github.com/leonapivato/ai-assistant/wiki/Action-plan" "Definition and example of an action plan"
    click C "https://github.com/leonapivato/ai-assistant/wiki/Advertised-capability-names" "What advertised capability names mean"
    click P "https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval" "How the selected call receives a permission decision"
    style S fill:#dbeafe,stroke:#2563eb,color:#172554
    style P fill:#dcfce7,stroke:#16a34a,color:#14532d
```

Read downward. The three reporting exits select no tool and make no call. Selecting a tool also makes no call yet: authorization follows. This map opens one step of acting; it does not choose the next step in a workflow.

## How it works

**Resolve the proposed capability.** The [advertised names](https://github.com/leonapivato/ai-assistant/wiki/Advertised-capability-names) are the vocabulary the registry supplies. Supported spelling variants and curated synonyms can resolve to an advertised name. Unknown names do not acquire a guessed tool. The registry returns candidates; selection owns the choice.

**Check arguments before ranking.** Each candidate's declared argument schema must accept the step's parameters. Candidates with mismatching arguments are removed before any preference is applied. If evaluation itself fails, selection stops instead of treating the remaining candidates as a safe alternative. These checks preserve the proposed values; they do not fill missing arguments or rewrite them. An absent schema imposes no argument constraint, which does not guarantee success or authorization.

**Compare declarations in a fixed order.** The first property that differs decides between two candidates. Later preferences cannot outweigh an earlier distinction.

| Order | Property | Preference |
| --- | --- | --- |
| 1 | Risk | Lower declared risk. |
| 2 | Reversibility | More reversible work. |
| 3 | Disclosure | Less sensitive declared disclosure; compare the tier lists in order, with an empty list first and a shorter matching prefix preferred. |
| 4 | Cost basis | Free, then per-call cost, then unknown cost. Monetary amounts are not compared. |
| 5 | Latency | Lower declared duration; an undeclared duration comes after every declared value. |
| 6 | Configured tool preference | Earlier position in the deployment's preference list; unlisted tools come after listed ones. |

The disclosure comparison orders tiers from less to more sensitive: operational, personal, then secret. A lower-risk tool can outrank a faster one. A configured favorite can only decide a tie on all five preceding properties. The rule compares declarations, not live measurements of quality or performance.

**A tie remains a tie.** If several candidates share the best rank, selection reports ambiguity. It does not use alphabetical order, call a model to pick one, or open an approval question of its own. No permission ruling or invocation has occurred on that path.

## Example

Suppose an illustrative booking step names `reserve_campsite`. Three tools advertise that capability:

| Candidate | Argument check | Declared risk | Selection consequence |
| --- | --- | --- | --- |
| Booking A | Rejects the supplied dates | Low | Ineligible before ranking. |
| Booking B | Accepts the arguments | Low | Selected ahead of Booking C. |
| Booking C | Accepts the arguments | High | Loses on the first ranking property, even if faster. |

Booking B still needs the applicable permission checks. If a fourth eligible tool ties Booking B on all six properties, the result is ambiguity and neither is selected. The example defines no actual booking integration.

## What the result means

| Result | Meaning |
| --- | --- |
| No capable tool | The resolved capability has no candidate. Acting records the corresponding skipped step. |
| Invalid parameters | No candidate accepts the arguments, or evaluation failed. The step remains pending; no selection or permission decision is committed. |
| Ambiguous capability | Several eligible tools share the best rank. The step remains pending with no committed selection or permission decision. |
| Selected tool | One candidate won. The hub can construct the request and apply disclosure and permission checks. Selection grants no authorization. |

Once a selected call and its permission decision are recorded, refusal is not a reason to try the next candidate. An approval covers the parts its question showed and is checked again before acting. [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) explains those paths.

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Advertised capability names](https://github.com/leonapivato/ai-assistant/wiki/Advertised-capability-names) | Definition and examples of the names matched before selection. |
| [Action plan](https://github.com/leonapivato/ai-assistant/wiki/Action-plan) | The proposal containing the step and its parameters. |
| [Permission and approval](https://github.com/leonapivato/ai-assistant/wiki/Permission-and-approval) | How the selected call can proceed, pause, or be refused. |

<details>
<summary>Sources and verification</summary>

Design and implementation inspected at [4e150836](https://github.com/leonapivato/ai-assistant/commit/4e150836f0a3b95352d36ce98bd41b123aecfef9), on 2026-09-10. Source review; the candidate comparison is illustrative.

- [ADR-0144](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0144-selection-prefers-the-least-severe-capable-declaration-and-opens-no-question-of-its-own.md) §§1–7 defines the unique minimum, six comparison keys, residual tie, and separation from permission. It replaces ADR-0037 §1's original refusal whenever several tools match; multiplicity alone is no longer ambiguity.
- [ADR-0145](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0145-arguments-are-checked-before-anyone-is-asked-and-one-dialect-is-read.md) §§1–4, 7, 9 places argument validation before ranking and permission. Its recorded amendment by ADR-0196 corrects depth-bound rationale, without changing these rules. Evaluation failure and an empty eligible set both produce `INVALID_PARAMETERS`; neither is a tool invocation failure.
- Checked against [eligible_candidates, selection_key, and select](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/selection.py) and [StepRunner.run and _select](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/runner.py). Capability resolution is the ADR-0053 path retained by ADR-0211 §7, checked in [capability_alias](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/capability_alias.py). A permission or egress refusal after selection belongs to the parent process, not one of this map's three exits.
- Controller direction (owner, 2026-09-27): **Direction, not ratified.** The page moved under Acting and "Execution" became acting or authorizing; "approval resumes the recorded work" became an approval covering the parts its question showed, checked again before acting. Once ratified this would supersede ADR-0037's resumption of the recorded step (§§2–5).
- Left open by the direction: where tool selection sits relative to authorizing (this page still selects before the permission check), and whether reads pass through it.

</details>
