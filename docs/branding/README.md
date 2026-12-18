# Portfolio visual identity

**Public branding update · December 16, 2026 · Variations documented December 18, 2026**

The living portfolio v1.1 establishes a consistent maroon-and-gold visual identity.

## Naming convention

- Full public name: **David F. Brake — AI Evaluation Portfolio**.
- Short public name: **AI Evaluation Portfolio** (for compact graphics, link labels and social profiles).
- Original project and repository: **AI Response Quality Evaluation**; retain the existing repository slug `ai-response-quality-evaluation` and [canonical GitHub address](https://github.com/davidfbrake/ai-response-quality-evaluation). The original project is the foundation of the expanded portfolio, not a competing public brand.
- Related publication: **Human Judgment in the AI Workflow**, a separate Substack publication sharing the same visual identity.
- Professional descriptors such as “Human-Centered AI Evaluation and Quality Assurance” describe the focus of the portfolio rather than serve as alternate titles. Preserve original titles and filenames of archived artifacts.

## Approved branding variations

These treatments reflect the established public portfolio and publication designs documented on December 18, 2026. They are complementary versions of one identity, not separate brands. Choose the variant appropriate to the medium rather than forcing every document or illustration into the same layout.

| Treatment | Approved use | Visual application | Reference |
|---|---|---|---|
| Maroon-led portfolio | GitHub masthead, portfolio and professional-introduction promotional graphics | Deep maroon or a maroon gradient, cream titles and text, light-gold emblem and fine border | [Masthead](portfolio-masthead.svg) · [Portfolio promotional graphic](../../social-media-assets/Instagram_AI_Evaluation_Portfolio.png) |
| Cream-led publication | *Human Judgment in the AI Workflow* promotional graphics and publication presentation | Cream field, maroon titles and readable text, gold emblem, border and restrained filigree; editorial images may retain their own colors | [Publication promotional graphic](../../social-media-assets/Instagram_Human_Judgment_Publication.png) |
| Print and PDF reading editions | Professional one-sheet, mission statement and portfolio reports | Light or white reading surface, maroon headings, high-contrast body text, gold border and integrated bottom-center filigree where applicable; preserve selectable text and usable links | [Professional one-sheet](../professional/David_F_Brake_Professional_One_Sheet.pdf) · [Mission reading edition](../mission/README.md) |
| Functional diagrams and native text | Mission diagrams, research figures and repository text pages | Maroon, gold and cream as appropriate; prioritize legible labels, contrast and the meaning of the diagram; use native platform text and theme colors when necessary | [Mission framework](../mission/framework.svg) · [Professional tagline](../mission/professional-tagline.svg) |

### Palette and typography

| Color | Reference value | Role |
|---|---|---|
| Deep maroon | `#39101F` | Dark end of the approved masthead gradient |
| Maroon | `#641E36` | Primary brand color; titles and accents on cream, dark background variant |
| Cream | `#F7F2E8` | Light reading or publication surface; text on maroon |
| Gold | `#A47C32` | Borders, filigree and decorative emblem on cream |
| Light gold | `#E3C78F` | Emblem, rules and supporting accent on dark maroon |

Use a readable serif display face (such as Georgia or Times New Roman) for branded titles and a clear sans-serif for supporting labels where appropriate. Standard readable PDF fonts and platform-native typography are permitted. Gold on cream is primarily decorative; do not substitute it for readable maroon or dark body text. Minor tonal or texture differences in existing raster artwork are acceptable when the recognizable palette and emblem remain intact.

### Shared elements and exceptions

- Retain the double-ring open-book-and-checkmark emblem with upper diamond on branded mastheads and promotional graphics. Use the light-gold version on dark maroon and the gold version on cream; do not stretch or replace the mark.
- Retain the gold diamond-and-leaf filigree and restrained border treatment where appropriate. The GitHub closing rule, PDF footer and promotional divider are medium-specific versions of the same motif. Do not require a logo or border on every functional chart, article illustration or native-text page.
- Preserve the publication's cream-led header and maroon-and-gold closing treatment when preparing future editions; retain recognizable publication naming and accessible captions or text alternatives.
- Use real, readable text when possible, empty alternative text for purely decorative marks, informative alternative text for images that convey information, and clickable destinations for printed URLs. Verify contrast and readability in the final medium.
- Historic editions keep their original designs and dates. New work should follow this standard; substantial changes to the emblem, core palette or public naming require author review before adoption. Presentation changes do not alter research evidence or conclusions.

## Visual standards

- Use the [open-book-and-checkmark emblem](portfolio-emblem.svg) as the common brand mark for the AI Evaluation Portfolio and *Human Judgment in the AI Workflow*. The open book represents literacy and continued learning; the checkmark represents human review and accountability. Preserve its double-circle outline and upper diamond. Use light gold (#E3C78F) on the maroon masthead and gold (#A47C32) on cream, without changing the geometry. The portfolio and publication may use different background treatments, but should share this emblem. Do not use the former document-and-magnifying-glass mark on new branded material. Where adjacent text already identifies the work, treat the emblem as decorative with empty alternative text.
- Use the shared [filigree SVG](portfolio-filigree.svg) as a bottom-center rule with mirrored leaves and a central diamond motif.
- For PDF presentation editions, integrate the motif with the footer rule. For GitHub Markdown pages, use the tested HTML picture-container markup below for the decorative closing rule. The inner image must retain an explicitly empty `alt` attribute. GitHub automatically wraps ordinary Markdown images and standalone HTML images in clickable anchors; an empty-alt image alone produces an unnamed focusable link. The picture container rendered the artwork without that anchor in the December 18, 2026 live check. Preserve meaningful text alternatives on all informative graphics and recheck the rendered accessibility behavior if GitHub changes its renderer.

  ```html
  <picture>
    <img src="relative/path/portfolio-filigree.svg" alt="" width="1200" height="60">
  </picture>
  ```

  Replace the example path with the correct relative path for each document. Keep the existing return navigation before the decorative footer. Do not wrap the picture container in a link.
- Use the shared [portfolio masthead](portfolio-masthead.svg) at the top of the repository landing page, the quality incident register, individual incident records and formal evaluation case studies. Reuse the same asset for future incident and case-study records, with their own Markdown titles and content immediately below it. The masthead uses a fixed 1200 × 220 aspect ratio and should not be stretched.
- Use this exact, meaningful alternative text for every embedded masthead: **David F. Brake — Human-Centered AI Evaluation and Quality Assurance. Accuracy, Accessibility, Accountability.** The SVG includes an accessible title and description with the same information. Keep the page-specific heading as real Markdown text immediately below the image.
- Use consistent formal evaluation titles: `Case Study NNN: Topic — Context` (three-digit numbering, no number sign). Match titles and numbered link labels on the portfolio landing page to the corresponding case study. Keep existing filenames and identifiers for link stability.
- Add a consistent return-navigation line to every detail Markdown page: `Return to portfolio home` (relative link to the root README), followed by a descriptive parent-section return link where applicable. Place the line before the decorative closing filigree, or at the end of the page if there is no filigree. Keep the landing page free of self-return links.
- Apply the shared maroon, gold and cream palette to the [professional mission tagline](../mission/professional-tagline.svg) and [integrated framework diagram](../mission/framework.svg). Preserve their wording, layout, accessible names and conceptual relationships; the archived mission PDF remains unchanged.
- Preserve readable typography, contrast, selectable text and link usability. Decorative treatment must not change substantive findings, evaluation scores or source records.

The public repository is a selected professional showcase, not a mirror of the private working ZIP. The original archived mission PDF and other original artifacts remain unchanged; the fillable master and internal development material are kept separately.

[Return to portfolio home](../../README.md) · [Return to project overview](../../README.md#project-overview)

<picture>
  <img src="portfolio-filigree.svg" alt="" width="1200" height="60">
</picture>
