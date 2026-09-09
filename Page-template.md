Use this template for concept pages. Home is the entry point and can use its own structure. Replace the bracketed instructions and omit sections that do not help explain the subject.

## Writing conventions

- GitHub supplies the page title. Do not repeat it as a `#` heading in the body; begin with the introduction and use `##` for sections.
- Start with the question the page answers and a short explanation. Define unfamiliar terms where they first appear.
- Keep one main diagram at one level of detail. Use short labels, wrap longer labels, and explain the arrows. Add detail in the prose or a focused linked page.
- Provide a larger-view link when the map is difficult to read inline. The link below uses [Mermaid Live's diagram view](https://mermaid.js.org/intro/getting-started.html); generate it from the page's Mermaid block and regenerate it whenever that block changes. The wiki block remains the maintained source.
- Keep implementation hashes, inspection dates, source references, and supporting technical notes in the collapsed **Sources and verification** section at the end.
- Keep qualifications that change how the diagram should be understood visible. A proposed design, an unresolved contradiction, or a known outdated explanation must be labeled beside the affected content.
- Use public, illustrative examples. Link published related pages only; omit discussion transcripts, progress logs, and future-page lists.

## Copyable template

````markdown
**[The question this page answers.]**

[A short explanation of the concept and its place in the system.]

## The map

[Open a larger diagram view (Mermaid Live)](GENERATED_VIEW_URL)

```mermaid
flowchart TD
    A["Input"] --> B["Processing"]
    B --> C["Result"]
```

[Explain what arrows and boundaries mean. State any essential scope limits.]

## How it works

[Explain the diagram in reading order. For a component map, use a
Responsibilities table instead. Keep names consistent with the diagram.]

## Example

[One concrete example, if it makes the explanation easier to understand.]

[Optional links to published related pages.]

<details>
<summary>Sources and verification</summary>

Implementation inspected at [SHORT_REVISION](COMMIT_URL), on YYYY-MM-DD.

[State what was inspected and any limits on the evidence. A code inspection
does not establish the configuration or behavior of a running deployment.]

- [Relevant implementation](REVISION_PINNED_CODE_URL).
- [Governing ADR, including relevant amendments](ADR_URL).

[Optional supporting technical notes. The wiki explains these sources;
it does not amend their decisions.]

</details>

[Back to Home](https://github.com/leonapivato/ai-assistant/wiki)
````
