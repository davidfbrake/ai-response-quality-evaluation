# CAP-08 — Accessibility and manuscript fidelity
2026-12-19 | RIP-001 | Internal automated and bounded visual inspection | Author review pending

## Inspectable evidence
Local baseline PDF David_F_Brake_Living_White_Paper_v0.2.pdf SHA256 c13384eee68175d08e1da15d1d3566cb704cb08887751669f23b7d161bb45932, 588773 bytes, 10 letter pages, PDF 1.7. Matches recorded baseline fingerprint; not a fresh binary download from GitHub. Commands: sha256sum, pdfinfo, pdfinfo -struct, PyMuPDF catalog/xref inspection, get_toc, get_links, get_text, metadata; pdftoppm page 6 rendered and visually inspected. GitHub Markdown directly fetched at docs/research/white-paper/Human_Judgment_in_AI_Evaluation_v0.2.md blob ad17fd8b79a1a0e770faf4516d2c0e04d477918f; inspected headings, link syntax, cover and reference excerpts and complete score table. No live AT or external source retrieval performed.

## Findings
- 08-F01 structural strengths: MarkInfo Marked true, StructTreeRoot present, Lang en-US, 31 bookmarks (10 H1, 21 H2), 21 Link structure elements and 21 URI annotations all on p10. PDF is unencrypted. Markdown has one title H1, ten H2 sections and 21 H3 subsections; heading labels align with PDF bookmarks. Not conformance certification.
- 08-F02 reading order: extraction samples follow section order, p6 table row sequence and p7 continuation; running headers and page numbers appear in ordinary text extraction. Actual tag traversal, artifact exclusion, keyboard focus and screen reader reading order not established. Cover figure has Alt entry (xref 6); visible title represented in alt rather than ordinary extracted cover text. Full alt adequacy, decorative artifact treatment and formula alternatives (two Formula tags) pending.
- 08-F03 table: p6 visually inspected, legible three-column eight-row table, no visible clipping in this render. One Table, eight TR, three TH with Column scope, 21 TD. Row labels are TD, not row headers; assess row-header semantics. Markdown table preserves all 24 cell texts including 29/34 (85.3%) and 24/36 (66.7%). No live table navigation tested.
- 08-F04 hyperlink fidelity deficiency: PDF has 21 URI annotations, 20 distinct targets (Substack home duplicated); Markdown has zero explicit HTTP Markdown links and reference labels without destinations. Restore descriptive links to pinned repository sources and external reference targets in a separately versioned correction; private reference 11 remains private. Verify destination alignment and accessibility separately; URI presence does not establish reachability.
- 08-F05 metadata: PyMuPDF reports empty title, author, subject and other conventional metadata fields; catalog DisplayDocTitle true and metadata stream present. Inspect XMP before concluding title absent across all metadata. Recommend explicit title/author and language in future release.
- 08-F06 bounded content fidelity: heading sequence, score table and reference labels 1–15 correspond; cover text alternative omits decorative artwork/running headers as disclosed, but merges metadata and disclosure paragraphs and omits the extracted cover strapline 'Human-directed research • CAFÉ and CAFÉ BREW remain pre-validation' (substance repeated elsewhere). Full paragraph-by-paragraph comparison, equations, lists and link labels pending. No claim of full equivalence.
- 08-F07 live assistive technology and conformance: not performed. No PDF/UA or WCAG conformance claim. No full visual review, contrast measurement or validator run. Test NVDA/Adobe Reader or equivalent and browser-rendered Markdown: title, headings, sequential reading, table cell/header associations, links, formulas, zoom/reflow and keyboard navigation. Record tool versions, tasks, observations, failures and independent reviewer if available.
- 08-F08 integrity: earlier external retrieval assertions remain qualified under CAP-03; this inspection verifies document features, not external citation accuracy.

## Proposed decisions
08-AD-001 accept bounded structural findings.
08-AD-002 prioritize restoration of reference hyperlinks in a future version.
08-AD-003 authorize planning metadata, table semantics and full fidelity remediation.
08-AD-004 preserve live AT and conformance limitations; require recorded tests before closure.
08-AD-005 authorize progression to CAP-09 rights and licensing while CAP-08 remains open.

All pending. No baseline PDF or Markdown edit, external contact or release authorization. CAP-03 hold active.

## Formal author decision — 2026-12-19

David F. Brake explicitly stated: “I formally approve 08-AD-001, 08-AD-002, 08-AD-003, 08-AD-004, 08-AD-005. Record these decisions in GitHub under RIP-001, preserving all limitations.”

- 08-AD-001: Approved bounded structural assessment, subject to evidence qualification below.
- 08-AD-002: Approved prioritization of reference hyperlink restoration in a future version.
- 08-AD-003: Approved corrective planning for metadata, table semantics and full manuscript fidelity.
- 08-AD-004: Approved preservation of live assistive technology and conformance limitations; documented testing required before closure.
- 08-AD-005: Authorized progression to CAP-09 rights and licensing assessment.

### Evidence qualification
The available execution record directly supports the GitHub Markdown inspection (blob ad17fd8b79a1a0e770faf4516d2c0e04d477918f), its heading sequence, score table and absence of explicit HTTP Markdown links. Prior PDF command outputs and hash computation are not inspectable in this record; PDF-specific structural counts, fingerprint match and cross-format fidelity assertions remain reported findings pending reproducible inspection. A page-six image was surfaced, but it does not authenticate PDF structural claims. Author approval does not establish verification or conformance. CAP-08 remains open and CAP-03 integrity hold remains active. No baseline edit, external contact or release authorization.


## ERR-09/10 implementation — 2026-12-19
Actual local read-only inspection of files/David_F_Brake_Living_White_Paper_v0.2.pdf: sha256sum c13384eee68175d08e1da15d1d3566cb704cb08887751669f23b7d161bb45932 matches recorded baseline. pdfinfo: 588773 bytes, 10 pages, PDF 1.7, tagged yes, encrypted no. PyMuPDF catalog Lang en-US, MarkInfo Marked true, StructTreeRoot 434 0 R; 31 bookmarks, 21 links; text lengths by page [1199,3457,3226,2583,3027,3127,3148,2398,2864,2642]. StructElem counts H1 10, H2 21, Table 1, TR 8, TH 3, TD 21, Formula 2, Figure 1. Standard metadata title/author/subject/keywords empty. No semantic reading order, alt text, table scope, visual rendering, live AT or full Markdown fidelity test performed in this pass. Local fingerprint match is not a fresh download of published GitHub bytes. No PDF edits.
Actual official web results:
- https://www.copyright.gov/title17/92chap1.html — turn833159view0 lines 177–201, 17 USC 102(a)/(b), 103: original fixed expression distinguished from methods and ideas; compilation rights limited to author contribution.
- https://www.copyright.gov/newsnet/2025/1060.html — turn919390view1 lines 10–16, Jan 29 2025: sufficient human-determined expression required; creative modifications/arrangements may qualify; prompts alone insufficient; AI assistance not categorical bar.
- https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository — turn919390view2 lines 38–49: default copyright absent license, public repository viewing/forking under platform terms; software-focused guidance, subject to statutory exceptions and existing rights.
- https://creativecommons.org/licenses/by/4.0/ — turn919390view3 lines 44–71: sharing/adaptation including commercial use, attribution, nonrevocability while compliant, other rights may limit use; deed summary not legal code.
No full CC legal code, alternative license deeds, publisher agreement or GitHub terms directly inspected in this pass. No ownership determination, legal advice, license grant or rights transfer. Earlier retrieval assertions remain withdrawn; new evidence supports bounded propositions only. ERR-09/10 open; CAP-03 hold active.
