Use this template for concept pages. Home is the entry point and can use its own structure. Replace the bracketed instructions and omit sections that do not help explain the subject.

## Writing conventions

- GitHub supplies the page title. Do not repeat it as a `#` heading in the body; begin with the introduction and use `##` for sections.
- Start with the question the page answers and a short explanation. Define unfamiliar terms where they first appear.
- Keep one main diagram at one level of detail. Use short labels, wrap longer labels, and explain the arrows.
- Keep the explanation and examples at the diagram's level of abstraction. Attribute behavior to the components shown at that level: a hub overview says what the hub does; its internal planner belongs on a page that opens up the hub. Examples may name concrete instances of the roles shown without tracing their internal mechanisms. Put deeper explanations on focused pages and supporting implementation notes in the collapsed footer.
- Provide a larger-view link when the map is difficult to read inline. The link below uses [Mermaid Live's diagram view](https://mermaid.js.org/intro/getting-started.html); generate it from the page's Mermaid block and regenerate it whenever that block changes. The wiki block remains the maintained source.
- Keep implementation hashes, inspection dates, source references, and supporting technical notes in the collapsed **Sources and verification** section at the end.
- Follow Home's future-vision framing: describe the intended system without per-feature availability labels, implementation-status legends, or repeated future-vision notices. Keep unresolved design choices or contradictions with governing ADRs explicit; use linked issues for work and status.
- Use feature-driven examples to show why the architecture matters to the user. They may describe the intended future experience under Home's framing; an illustration does not create a milestone commitment.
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

[One concrete example at the same level of abstraction, if it makes the
explanation easier to understand. Name concrete instances of the roles shown;
keep their internal mechanisms out of the walkthrough.]

[Optional links to published related pages.]

<details>
<summary>Sources and verification</summary>

[Identify the governing design sources. If code informed the explanation,
record: Implementation inspected at SHORT_REVISION (linked), on YYYY-MM-DD.]

[State how these sources inform the intended design and any unresolved design
questions. Keep implementation status in code, tests, and linked issues.]

- [Relevant implementation](REVISION_PINNED_CODE_URL).
- [Governing ADR, including relevant amendments](ADR_URL).

[Optional supporting technical notes. The wiki explains these sources;
it does not amend their decisions.]

</details>

[Back to Home](https://github.com/leonapivato/ai-assistant/wiki)
````
