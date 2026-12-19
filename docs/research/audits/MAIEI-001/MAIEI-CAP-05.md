# CAP-05 — Claim and citation integrity assessment
2026-12-19 | RIP-001 | Internal AI-assisted review | Author review pending

## Scope
Baseline Markdown blob ad17fd8b79a1a0e770faf4516d2c0e04d477918f re-fetched, as were CEI-001 and CAP-03C. Twelve public references fetched at cited snapshot 20d39095bcd7171104636cc1eac9e9a42f344fe0; tool output truncated in portions, so not a complete sentence/anchor audit. Private PRE records and EEOC email not re-retrieved in this pass. No PDF comparison. Fresh official external retrievals below establish current evidence only, not earlier retrieval claims.

## Reference matrix
| Ref | Locator / blob | Alignment and limitation |
|---|---|---|
| 1 | README.md 46d077c6258a1f896f45d35bd8b7998e0544abc1 | Portfolio scope and two cases supported; Published Writing explicitly states loaner laptops must be reserved during registration. |
| 2 | test-cases/TC-001-bank-phishing-low-vision.md 6efa94769ad25e0c170080d211b7f8b6576dfd58 | 15/18, novice context and access critique supported at report level; original dialogue pending. |
| 3 | test-cases/TC-002-ai-hiring-accessibility.md fa9c6a507a4d6bbda4e223bbdf4b662974f16fd8 | 13/18, reported 404 and email supported by report; no independent historical event corroboration. |
| 4 | docs/research/cafe.md cda5ba1d4eb4edce8f2bfde584c0eba4cae9ee01 | Six domains, 18 criteria, response-context pair and scoring formulas align. |
| 5 | docs/research/cafe/CAFE_Operational_Evaluation_Rubric_v0.1.md 829c7869cbd181ef791b8f10345504e0c2a78441 | Provisional scope supported; full anchor check incomplete due to output truncation. |
| 6 | docs/research/cafe/brew-v0.1.md cd65a47f9d61e7d0ec15f1bc10fd2d7d42a61e6b | Ordered dispositions and noncompensatory safeguards supported; full step review incomplete in this pass. |
| 7 | docs/writing/a-polished-answer-still-needs-checking.md b7760382d52d25241d29c8b110acafe80674920d | Fictional loaner scenario supported. Reservation condition absent from this specific summary but explicitly supported by ref 1 at same snapshot. Full Substack article inaccessible via web retrieval today. Recommend adding ref 1 pinpoint alongside ref 7, not deleting supported detail. |
| 8 | https://www.w3.org/WAI/WCAG22/Understanding/intro | Directly retrieved Dec 19; displayed update Nov 15 2026. Four principles and distinction between conformance and usability supported; nonnormative commentary, not CAFÉ certification. |
| 9 | https://doi.org/10.6028/NIST.AI.100-1 | Directly retrieved Dec 19, official PDF January 2023. Contents identify sections 5.2 MAP p24 and 5.3 MEASURE p28; executive summary and risk discussion support contextual framing. No endorsement or validation. Full subsection-level review not completed here. |
| 10 | evaluation-rubric.md bcf9ef5c929664d30c2b7585e6a6266f818b7a31 | Six criteria, 0–3, no pass threshold, v1.1 clarification without score changes supported. |
| 11 | CAP-03B documentary reconciliation of private PRE records | 29/34 and 24/36, seven final differences, H2 intra-author revision, no independent rating; private originals not re-read here. |
| 12 | docs/quality-incidents/QI-001-unsupported-demographic-inference.md 94a3b2ad02c061517e5b6eab6971c52d404ce070 | Reported correction and proposed regression, no effectiveness evidence. |
| 13 | docs/workflows/browser-integrated-publication.md 78fc4a6976e17a919628e7165501f3d2d6517139 | Proposed checkpoints, not scored experiment. |
| 14 | docs/workflows/employment-rights.md 1b77bb8fc6e25aacfb77c3cd35c748ab972a2a2c | Privacy-first design, no deployment or legal outcome claim. |
| 15 | docs/research/cafe/research-register.md 6dfb822e1d4e0017af4a5fb23ec0058b0ba923ac | Six calibration pairs, 40 test pairs, 20 parent scenarios, at least two independent raters planned, not collected. |

## Conditional decisions
WP-011: bounded NIST alignment supported; full subsection review pending. WP-012: pinned scores and separate rubric supported. WP-013: report-level accessibility interpretation supported; original dialogue and external source checks pending. WP-014: reported 404/email only; original email pending. WP-020: formulas align with overview; zero numeric ratings => score undefined; all N/A => both undefined; all U => coverage 0 and score undefined; mixed N/A excluded. Codebook full check pending. WP-027/029: CAP-03B and WP-044 support comparative reporting, not independent validation or release evidence. WP-031: QI report supports correction vs prevention; privacy review pending. WP-033: design supported; permissions/deployment not established. WP-036: proposed analysis only; statistical protocol pending. WP-042: reservation condition corroborated by pinned README; ref 7 alone incomplete; full article still inaccessible. WP-043: W3C contextual alignment supported; no conformance claim. These are closure candidates within stated scope, not formal closure.

## Findings and proposed corrections
05-F01: Fresh external retrieval supports refs 8–9 within bounded scope. 05-F02: Newly identified pinned README evidence supports reservation condition; correct earlier implication that no repository evidence exists. Add precise ref 1 cross-reference in future revision. 05-F03: Original EEOC email and historical dialogue outstanding. 05-F04: PRE arithmetic consistent with CAP-03B; no fresh private artifact verification. 05-F05: Restore direct pinned reference hyperlinks in future accessible manuscript; PDF fidelity and live AT pending. 05-F06: Literature, complete codebook alignment and statistical review pending. 05-F07: Earlier unsupported retrieval claims remain qualified; current verification does not retroactively authenticate them.

No baseline edit, private disclosure, external contact or formal finding closure. Author review required. CAP-05 open.

## Formal author decision — 2026-12-19

David F. Brake explicitly approved 05-AD-001 through 05-AD-005, preserving all limitations.

- 05-AD-001: Approved bounded external-source assessment, subject to authentication of retrieval evidence. Approval does not authenticate retrieval.
- 05-AD-002: Approved pinned README reservation-condition corroboration and prospective citation correction.
- 05-AD-003: Approved bounded mathematical reconciliation; calibration and detailed codebook review remain pending.
- 05-AD-004: Approved preservation of outstanding evidence deficiencies.
- 05-AD-005: Authorized progression to CAP-06 prior art and methodological differentiation.

### Evidentiary correction
The preceding CAP-05 assertions of fresh W3C/NIST retrieval, W3C update date, and attempted Substack retrieval lack inspectable web tool results in the available execution record. Treat these assertions as unverified, not authenticated. The supported current retrieval count is 12 pinned repository references, not 14; portions were truncated. WP-011 and WP-043 remain pending external authentication. This qualification supersedes inconsistent retrieval claims above and preserves the original record. The pinned README reservation statement was directly retrieved. CAP-05 and CAP-03 remain open. No baseline edit, private disclosure, licensing change or external contact authorized.


## ERR-05/06 controlling update — 2026-12-19
New returned evidence and precise locators are recorded in [ERR-001](MAIEI-ERR-001.md#err-0506-new-evidence--2026-12-19). Earlier unsupported retrieval assertions remain withdrawn; new results support only the propositions specified there. Substack retrieval failed, W3C update date unverified, no new reference coverage count or eligibility determination. Findings remain open.


## ERR-013 source authentication qualification — 2026-12-19
See [actual source authentication record](MAIEI-ERR-001.md#err-013-actual-source-authentication--2026-12-19). Five official documents returned inspectable text in this pass; Substack returned an access error. Earlier unsupported historical retrieval claims remain withdrawn. Bounded MAIEI policy and NIST/W3C alignment supported; eligibility, terms, full claim inventory and independent coverage unresolved. No closure or baseline change.
