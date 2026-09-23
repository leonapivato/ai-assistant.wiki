[Home](https://github.com/leonapivato/ai-assistant/wiki) → **Page template**

Choose the process or definition format below for concept pages. Home is the entry point and can use its own structure. Replace the bracketed instructions and omit sections that do not help explain the subject.

## Choose the format

| Reader's question | Format | Main explanation |
| --- | --- | --- |
| How does this work proceed? | Process page | A map of activities, decisions, and outcomes, followed by an explanation and example at the same level. |
| What does this term mean? | Definition page | A direct definition, concrete example, and the distinctions needed to interpret it. No map is required. |

Responsibility and input overviews can use the map format too. Explain what their arrows mean; do not imply that a relationship or an input is a sequence of work. In all maps, readers should understand the displayed level without opening every link. Link an activity to its detailed process and a term to its definition when that extra explanation is useful.

## Writing conventions

- GitHub supplies the page title. Do not repeat it as a `#` heading in the body; place a compact breadcrumb first, then the introduction, and use `##` for sections.
- Begin with a breadcrumb of linked ancestors and the current page in bold, such as Home → System overview → **Hub**. Follow the primary-parent map in the maintainer guide. Home is the root and needs no breadcrumb.
- Use **Explore deeper** for direct children and **Related pages** for useful links across branches, before the collapsed sources. Give each destination a short description of what the reader will learn. Breadcrumbs provide the route to ancestors; do not list ancestors as children. Omit empty navigation sections.
- Link related concepts naturally within the explanation, including across branches. Give each topic one primary home and link to its details. Replace the generic “Back to Home” footer with these navigation elements.
- Organize around a reader’s question. Component pages explain ownership and relationships; walkthroughs explain cooperation across components. Split out a topic when its explanation needs a different level of detail or its own question, rather than building an exhaustive subsystem catalogue.
- Start with the question the page answers and a short explanation. Define unfamiliar terms where they first appear.
- On process and overview pages, make the main diagram the page's central explanation. Keep it at one level of detail, with short labels, wrapped longer labels, and supporting text that explains its arrows and decisions. Definition pages use their definition and example as the central explanation.
- Use full published page URLs for Mermaid node links. Section-fragment navigation has changed the URL without scrolling in the review browser, so diagram links should not depend on it. A short local explanation can sit under a matching heading below the map without a node link. Use a child page when a distinct question needs its own diagram, example, or several related rules; group related nodes into one explanation rather than creating a page for every box or diamond.
- Treat child pages as leaves by default. Subdivide only when a distinct reader question needs another level of explanation. Keep the parent focused on its map and a short example; move detailed artifacts and rules to their primary child page.
- Keep the explanation and examples at the diagram's level of abstraction. Attribute behavior to the components shown at that level: a hub overview says what the hub does; its internal planner belongs on a page that opens up the hub. Examples may name concrete instances of the roles shown without tracing their internal mechanisms. Put deeper explanations on focused pages and supporting implementation notes in the collapsed footer.
- Provide a larger-view link when the map is difficult to read inline. The link below uses [Mermaid Live's diagram view](https://mermaid.js.org/intro/getting-started.html); generate it from the page's Mermaid block and regenerate it whenever that block changes. The wiki block remains the maintained source.
- Keep implementation hashes, inspection dates, source references, and supporting technical notes in the collapsed **Sources and verification** section at the end.
- Describe the system as the code at the inspected revision implements it. Do not describe proposals, open design choices or unimplemented ADR clauses as behavior; where one matters to the reader, name it in the sources as a gap and link the issue or ADR. No per-feature status legends in the body.
- Use feature-driven examples to show why the architecture matters to the user. An example may name illustrative values and integrations, but the behavior it walks through is the implemented behavior.
- Use public, illustrative examples. Link published related pages only; omit discussion transcripts, progress logs, and future-page lists.

## Process and overview template

````markdown
[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Parent page](PARENT_PAGE_URL) → **Current page**

[Use the actual ancestor chain; omit Parent page when Home is the direct parent.]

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

## Explore deeper

| Page | What you’ll understand |
| --- | --- |
| [Published direct child](PAGE_URL) | [The question this page helps answer.] |

[Include published direct children only. Omit this section if there are none.]

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Published related page](RELATED_PAGE_URL) | [Why this connection helps the reader.] |

[Use cross-links, not ancestors or duplicates of the children above. Omit if empty.]

<details>
<summary>Sources and verification</summary>

[Identify the governing design sources. If code informed the explanation,
record: Implementation inspected at SHORT_REVISION (linked), on YYYY-MM-DD.]

[State how these sources inform the explanation, and name any gap between a
decision and the code at that revision. Keep status in code, tests, and issues.]

- [Relevant implementation](REVISION_PINNED_CODE_URL).
- [Governing ADR, including relevant amendments](ADR_URL).

[Optional supporting technical notes. The wiki explains these sources;
it does not amend their decisions.]

</details>

````

## Definition template

```markdown
[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Ancestors in order] → **Term**

**What does [term] mean?**

[One short paragraph defining the term and its role in the system.]

## Example

[A concrete example: a value, a short artifact, or a situation. Explain its
meaning. Label illustrative artifacts and excerpts so readers do not mistake
them for a captured run or a complete schema.]

## How to interpret it

[Explain the few distinctions needed to use the term correctly, including
what it does and does not establish. Link to the owning processes for flow.]

## Related pages

| Page | What you’ll understand |
| --- | --- |
| [Related process](PUBLISHED_PAGE_URL) | [Where this term matters.] |

<details>
<summary>Sources and verification</summary>

[Governing ADRs, relevant amendments, and revision-pinned implementation
evidence, as in the process template. Keep unsettled design choices explicit.]

</details>
```

Use the breadcrumb for the primary parent and Related pages for other processes using the term. Add Explore deeper only when the definition has a justified child. Avoid a separate glossary hierarchy that duplicates the same definition in several places.

## Related guidance

| Page | What you’ll understand |
| --- | --- |
| [Maintaining the wiki](https://github.com/leonapivato/ai-assistant/wiki/Maintaining-the-wiki) | How reviews, source authority, and publishing work. |
