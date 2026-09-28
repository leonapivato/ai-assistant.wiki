[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Hub](https://github.com/leonapivato/ai-assistant/wiki/Hub) → [Controller](https://github.com/leonapivato/ai-assistant/wiki/Controller) → [Planning](https://github.com/leonapivato/ai-assistant/wiki/Planning) → [Planner inputs](https://github.com/leonapivato/ai-assistant/wiki/Planner-inputs) → **Shown files**

**What does it mean for a file to be shown to the planner?**

**Shown files** are the entries in the file listing supplied to this activation's planning. Each entry gives a file's name, size, and modification time. The planner sees a label such as `F2` with which it can request that file.

Seeing the listing is different from receiving the file's contents. The contents enter the evidence only through a successful file read.

## Example

An illustrative listing might be presented as:

```text
F1  "packing-list.txt"  (820 bytes, last changed 2026-09-10T16:00:00+00:00)
F2  "trip-notes.md"     (2048 bytes, last changed 2026-09-09T12:00:00+00:00)
```

To request the second file, the model can include this excerpt in its proposal:

```json
{"read_request": {"file": "F2"}}
```

It names the shown entry. It does not ask the hub to interpret `"trip-notes.md"` as an arbitrary filesystem path.

## How to interpret the listing

**The hub obtains it once per activation.** Every planning round receives the same listing. Therefore `F2` continues to name the same entry across those rounds. Labels do not survive into later activations.

**The source bounds the listing.** The configured file source determines the readable root, supported entries, ordering, and limits. The planner is not given an unrestricted filesystem browser.

**A listed file is not guaranteed to be fetchable later.** It may have changed, disappeared, or no longer satisfy the source's checks. Servicing still validates the fetch. Listing metadata is a report from listing time, not a promise about the later contents.

**Names remain external data.** They are rendered as quoted text, and never become instructions. The planner-facing `ShownFile` value contains name, size, and modification time; source tokens and fetch handles remain outside the planner. The `F` label is derived from the entry's position.

**An empty listing says only that no file is nameable in this activation.** It does not distinguish an unconfigured source, an empty folder, or a source that could not be read. A filename in the user's message or a retrieved record does not by itself add an entry to the shown set.

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Read request](https://github.com/leonapivato/ai-assistant/wiki/Read-request) | The file-ask field and how it differs from other read kinds. |
| [Read servicing](https://github.com/leonapivato/ai-assistant/wiki/Read-servicing) | What happens when the hub resolves and fetches an entry. |
| [Supplied evidence](https://github.com/leonapivato/ai-assistant/wiki/Supplied-evidence) | Where successfully fetched records join the activation's information. |

<details>
<summary>Sources and verification</summary>

Design and implementation inspected at [4e150836](https://github.com/leonapivato/ai-assistant/commit/4e150836f0a3b95352d36ce98bd41b123aecfef9), on 2026-09-10. Source review; examples are illustrative.

- Controller direction (owner, 2026-09-27): **Direction, not ratified.** Only vocabulary changed: "turn" is now "activation" and a revised call is a later planning round. ADR-0230 §3's turn lifetime of the listing is read as the activation's.
- Left open by the direction: whether a fetched file's contents count as outside content that digesting must read first.
- [ADR-0230](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0230-the-planner-names-a-file-it-was-shown-and-the-loop-fetches-it-into-the-supply.md) §§2–4 governs listing membership, ordinal labels, turn lifetime, and the planner-facing projection; §6 governs the configured source and its limits. Its recorded ADR-0231 and ADR-0240 amendments change servicing order, not this listing contract.
- [ADR-0098](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/docs/adr/0098-ingested-content-is-data-never-instruction.md) supplies the external-content rendering rules. Checked against [ShownFile and SourceListing](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/core/types.py), [file label and listing rendering](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/planning/planner.py), and [local-file servicing](https://github.com/leonapivato/ai-assistant/blob/4e150836f0a3b95352d36ce98bd41b123aecfef9/src/ai_assistant/orchestration/reads.py). The displayed listing is illustrative formatting, with the same information as the input.

</details>
