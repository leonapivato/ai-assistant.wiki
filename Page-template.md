[Home](https://github.com/leonapivato/ai-assistant/wiki) → **Page template**

Every page follows the shape of [Home](https://github.com/leonapivato/ai-assistant/wiki): a question, a short answer, one picture, then only the sections that add something. Copy the skeleton below and delete what the page doesn't need.

## Rules

- **Say it once.** A picture needs no caption that repeats the intro; a table needs no paragraph that restates it. If the picture or a table already says it, cut the sentence.
- **Stay at one level.** Say what the parts shown do, not how they work inside. Implementation details (models, packages, protocols) belong on a deeper page or in the sources.
- **The design, not its progress.** Describe the design as ratified, and the owner's direction where it goes further. The prose never says what exists today or what is not built; pictures draw unbuilt parts dashed, labelled "not yet implemented", and the sources give each claim's status (built, ratified but not built, or direction not ratified — see the [maintainer guide](https://github.com/leonapivato/ai-assistant/wiki/Maintaining-the-wiki)). Detailed proposals get no page.
- **The opening stays conceptual.** The first section answers the page's own "what is X?" in general terms, with no concrete instances; examples go deeper down.
- **One home per topic.** Link to a topic's page instead of explaining it again.
- **The question is a header.** The page's question is a `##` header straight after the breadcrumb, as on Home, and the short answer follows it.
- **Breadcrumb first.** List every ancestor from Home, following the parent map in the [maintainer guide](https://github.com/leonapivato/ai-assistant/wiki/Maintaining-the-wiki). GitHub supplies the page title, so the body has no `#` heading.
- **Pictures:** a Mermaid block by default, placed straight under the intro with no heading. Use full page URLs for node links. Add a Mermaid Live link only if the picture is hard to read inline. Where Mermaid's layout cannot show the idea, draw an SVG in `images/` and give it complete alt text.
- **Examples** use public, illustrative values and walk through the design at the page's level.

## Skeleton

Sections marked *optional* go only where they help.

````markdown
[Home](https://github.com/leonapivato/ai-assistant/wiki) → [Parent](PARENT_URL) → **This page**

## [The question this page answers, such as "How does … work?" or "What is …?"]

[Two or three sentences that answer it. Bold each term where it is defined.]

```mermaid
flowchart LR
    A["Input"] --> B["This part"] --> C["Result"]
```

## [Topic] at a glance     <!-- optional: the parts and what each does -->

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

- [Claim]: **Built** / **Ratified, not built** / **Direction, not ratified** — [ADR clause, code, or owner ruling, revision-pinned](URL), and any conflict between the decision and the code.

</details>
````
