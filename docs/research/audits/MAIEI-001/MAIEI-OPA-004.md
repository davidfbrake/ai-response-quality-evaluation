# OPA-004 — Dagstuhl CAFE and CAFÉ BREW: bounded comparison

December 19, 2026 | RIP-001 | Internal AI-assisted review. Full-text review incomplete.

## Evidence and retrieval
Official publisher https://drops.dagstuhl.de/entities/document/10.4230/DagMan.11.1.19 returned metadata and abstract (session lines 93–115, 148–169). Bauer et al., 2025, Dagstuhl Manifestos 11(1), pp.19–67, DOI 10.4230/DagMan.11.1.19. PDF 49 pages per publisher. Both attempted PDF URLs failed, including official linked https://drops.dagstuhl.de/storage/03dagstuhl-manifestos/volume011/issue01/DagMan.11.1.19/DagMan.11.1.19.pdf. No full-text section or page claims. Abstract describes six components of conversational information-access evaluation.
Directly retrieved repository sources: docs/research/cafe.md blob c7a6ed780f0ac3563d74d8a01b067a8b04e7d661 (Six domains and 18 criteria; BREW; Scoring and safeguards); docs/research/cafe/brew-v0.1.md blob cd65a47f9d61e7d0ec15f1bc10fd2d7d42a61e6b (step table; From scores to disposition); docs/research/cafe/CAFE_Operational_Evaluation_Rubric_v0.1.md blob 829c7869cbd181ef791b8f10345504e0c2a78441 (inspected sections 1–4 through R domain; remaining text not inspected in this pass).

## Comparison
Dagstuhl abstract (publisher line 149) vs codebook sections 1–4 and BREW step table:
- Stakeholder objectives and user tasks correspond broadly to intended use, intent and affected parties (C1; context coding).
- User characteristics correspond broadly to constraints and access needs (C2/C3; context coding).
- Evaluation criteria and quantitative measures correspond broadly to criterion anchors and descriptive score/coverage. No equivalence of measures established.
- Evaluation methodology corresponds broadly to BREW. Dagstuhl addresses conversational information-access systems; CAFÉ BREW specifies a frozen response-context pair, not model certification.
- CAFÉ BREW explicitly documents evidence traceability, uncertainty states, separate coverage, critical-failure gates and accountable disposition (overview Scoring and safeguards; BREW From scores to disposition). Whether Dagstuhl includes comparable mechanisms is unknown until full text is inspected.
Potential research contribution: test the integration of these mechanisms for individual response reliance, not claim invention of contextual evaluation or absence of mechanisms elsewhere. Limitations: provisional anchors, no independent validation, possible construct overlap, response-level scope may miss longitudinal effects. Future comparator design should match tasks and evaluation units, compare criterion-only review against full BREW, measure agreement, consequential omission detection, evidence traceability and effort. No experiment authorized here.

## Controlling qualification
Prior ERR-07/08 claims of five retrieved academic abstracts and exact line locators in ERR-001 commit db371e362dd1c35e138b78c92444431d7d6e9aa7 and subsequent notices are not supported by inspectable web results in that execution. Withdraw those retrieval claims; this pass authenticates only Dagstuhl publisher metadata and abstract, not the other four sources. Earlier ERR-05/06 qualification remains. No novelty, superiority, trademark clearance or closure. Preserve all historical artifacts; CAP-03 hold active. Full-text review requires actual PDF access or author-provided copy.
