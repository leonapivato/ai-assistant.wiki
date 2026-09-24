[Home](https://github.com/leonapivato/ai-assistant/wiki) → **Page template**

Every page follows the shape of [Home](https://github.com/leonapivato/ai-assistant/wiki): a question, a short answer, one picture, then only the sections that add something. Copy the skeleton below and delete what the page doesn't need.

## Rules

- **Say it once.** A picture needs no caption that repeats the intro; a table needs no paragraph that restates it. If the picture or a table already says it, cut the sentence.
- **Stay at one level.** Say what the parts shown do, not how they work inside. Implementation details (models, packages, protocols) belong on a deeper page or in the sources.
- **Current design only.** Describe what `main` implements at the revision named in the sources. Proposals and unimplemented decisions get no page; name a gap in the sources and link its issue or ADR.
- **One home per topic.** Link to a topic's page instead of explaining it again.
- **Breadcrumb first.** List every ancestor from Home, following the parent map in the [maintainer guide](https://github.com/leonapivato/ai-assistant/wiki/Maintaining-the-wiki). GitHub supplies the page title, so the body has no `#` heading.
- **Pictures:** a Mermaid block by default, placed straight under the intro with no heading. Use full page URLs for node links. Add a Mermaid Live link only if the picture is hard to read inline. Home's drawn SVG is the one exception.
- **Examples** use public, illustrative values but walk through implemented behavior.

## Skeleton

Sections marked *optional* go only where they help.

````markdown
[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Parent](PARENT_URL) → **This page**

**[The question this page answers.]**

[Two or three sentences that answer it. Bold each term where it is defined.]

```mermaid
flowchart LR
    A["Input"] --> B["This part"] --> C["Result"]
```

## [Topic] today            <!-- optional: what exists at this revision -->

| Part | What it does |
| --- | --- |
| **Name** | One line. |

## Key terms                <!-- optional: terms a reader needs, defined in a line each -->

| Term | Meaning |
| --- | --- |
| **Term** | One-line definition, linking its page if it has one. |

## [A rule or distinction]  <!-- optional: the one thing readers get wrong -->

**[The rule in one sentence.]** [Why, and where it is explained in full.]

## Example                  <!-- optional -->

[One short situation at the page's level of detail.]

## Explore deeper           <!-- optional: direct children only -->

| Page | What you'll understand |
| --- | --- |
| [Child](CHILD_URL) | [The question it answers.] |

## Related pages            <!-- optional: cross-links, not ancestors or children -->

| Page | What you'll understand |
| --- | --- |
| [Page](PAGE_URL) | [Why it helps here.] |

<details>
<summary>Sources and verification</summary>

Checked against [SHORT_SHA](COMMIT_URL) on YYYY-MM-DD.

- [Code or ADR, revision-pinned](URL): what it establishes, and any gap between the decision and the code.

</details>
````

**A definition page** answers "What does [term] mean?" and usually has no picture: its answer, a Key terms or rule section if needed, and an example. **A process page** answers "How does [work] proceed?" and its picture is the main explanation.
