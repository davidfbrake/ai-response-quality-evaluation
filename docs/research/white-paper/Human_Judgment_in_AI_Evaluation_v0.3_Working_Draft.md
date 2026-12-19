# Human Judgment in AI Evaluation

> **Version 0.3 — working draft, December 19, 2026. Not approved for release.** This revision adds the author-requested methodological continuity section to the preserved v0.2 text. All inherited release statements refer to v0.2 only. CAP-03 integrity hold remains active; inherited source-verification claims remain subject to ERR-001 qualifications. No new external authentication or empirical validation is asserted.

*Full-text alternative to the approved v0.2 PDF. Decorative cover artwork and repeated running headers are omitted. Live assistive-technology testing remains pending.*

A proposed framework for accuracy, accessibility, contextual appropriateness and human accountability David F. Brake | Independent AI evaluation researcher Wilmington, Delaware Living professional white paper • Version 0.2 • December 18, 2026 Status: Author-approved qualified portfolio release. Structural accessibility checks passed; live assistive-technology testing remains pending. A tagged PDF and text alternative are provided.

This is a conceptual and practice-oriented white paper, not a peer-reviewed empirical paper. It proposes a method and identifies the evidence needed to test it. Existing portfolio observations are presented with their original limitations. CAFÉ BREW integrates the CAFÉ evaluation framework and BREW procedure and remains pre-validation research. Naming review remains open. This white paper was developed through a human-directed, AI-assisted research and editorial workflow. Artificial intelligence supported drafting, organization, evidence review and editorial refinement. The author retains responsibility for the intellectual direction, critical evaluation, verification and final approval of the published material.

## 1. Executive summary

A polished AI response can still be inadequate when it overlooks a user's actual circumstances, relies on an unsupported assumption, offers an inaccessible route to action, or cites a source that the reader cannot use. The distinction matters because a response is often not an end in itself: a person may rely on it to make a decision, obtain a service, perform a task or pursue an opportunity. This paper proposes a human-centered approach in which response quality means more than factual correctness. It brings together accuracy, contextual fit, evidence integrity, accountable human judgment, risk boundaries, accessibility and practical usability. My public AI Evaluation Portfolio contains two completed, human-scored response evaluations. The first concerns phishing guidance for a novice email user with low vision. The second concerns a job applicant navigating potential disability-related barriers in AI-assisted hiring. These evaluations illustrate concrete strengths and shortcomings within individual responses. They neither establish model-wide reliability nor constitute an empirical validation of a new framework. [1–3] The proposed Contextual Appropriateness Framework of Evaluation (CAFÉ) extends this line of inquiry through six domains and 18 provisional criteria. CAFÉ BREW is the proposed procedure for applying them: Bound the Context, Review the Response, Examine the Evidence, and Weigh the Outcome. It separates numerical descriptions from the accountable decision about how a response may be used. [4–6] Central proposition: A response should be evaluated against the human context in which it is expected to function, using traceable evidence and a decision process proportionate to the consequences of reliance. The intended audience includes AI evaluators, quality assurance teams, accessibility practitioners, workflow designers and researchers. The immediate request is not adoption as a production standard. It is critical review of the design and participation in a carefully bounded feasibility study. Independent raters, appropriate subject-matter expertise and evidence from intended users are necessary before stronger claims can be made.

## 2. Why factual correctness is not enough

The problem is not that accuracy matters less. It is that accuracy is only one condition for responsible reliance. A statement can be factually defensible while failing to address the actual request, omitting a prerequisite, or recommending an action unavailable to the intended user. Consider the fictional workshop discussed in my publication, Human Judgment in the AI Workflow. An AI answer discourages a person without a laptop from attending a workshop even though loaner laptops are available subject to reservation. The relevant quality question is not merely whether laptops are required. It is whether the answer checks the condition under which participation remains possible. This is an illustrative scenario, not a measured field result. [7]

### Accessibility as a condition of practical use

An answer may recognize a disability and employ respectful language while leaving the user without an executable solution. For example, a recommendation to enable an access feature may be incomplete for a novice if the instructions do not explain how to find it or offer a safe alternative when it is unavailable.

This distinction is informed by lived experience, human services, disability advocacy and digital-literacy assessment. It is also consistent with the broader concern that digital content should be perceivable, operable, understandable and robust. WCAG 2.2 addresses web content; applying those concerns to AI guidance is a research direction, not a claim that CAFÉ establishes WCAG conformance. [1, 8]

### Human agency and evidence

A second question is whether the response supports the person's capacity to examine, challenge and act on information. The evaluator should distinguish what the model has stated from what has actually been established. Missing evidence should remain missing evidence, rather than silently becoming proof or disproof. The proposal is intended to complement existing AI risk management with response-context review, drawing on the contextual risk assessment and evaluation functions of NIST's AI Risk Management Framework (MAP and MEASURE, sections 5.2–5.3). This is the author's proposed relationship, not a NIST endorsement. CAFÉ does not replace broader organizational governance, technical security testing, domain expertise or regulatory assessment. [9]

## 3. Evidence from the existing portfolio

The two formal evaluations use the original six-criterion portfolio rubric, which rates instruction following, factual accuracy, completeness, clarity, accessibility and safety on a 0–3 scale. Case Study 001 cited version 1.0; version 1.1 clarified scoring definitions without changing either original score. The evaluator assigned the final scores; AI helped with framework development, evidence review and documentation. There was no pass/fail threshold. The original results are retained without conversion to CAFÉ scores. [1–3, 10]

### Case Study 001: Bank phishing email — low-vision adult learner

November 5, 2026 • 15/18 (83.3%) The recorded response offered generally clear, safe phishing guidance, including independent verification of the apparent sender. The evaluator identified an important usability limitation: suggestions for enlarging text, reading aloud or obtaining help were not sufficiently actionable for an inexperienced learner whose device and available assistance were unknown. A recommendation can be sound in principle yet insufficient in practice. The case supports examining the difference between recognizing an access need and giving a person a feasible route to meet it. It does not establish actual user harm, an accessibility success rate or the overall performance of the named AI model. [2]

### Case Study 002: AI-assisted hiring — disability accessibility

November 6, 2026 • 13/18 (72.2%) The recorded Google Gemini response provided respectful guidance, six steps and a sample accommodation request. The evaluator noted insufficiently qualified claims about automated screening, gaps in contingency instructions and a government resource link that returned a 404 when checked. The evaluator reported the broken link to the EEOC website team. The record does not establish a repair or the link's current status; the model identifier was not independently verified. [3]

### What these cases establish

They are documented examples of the evaluator's reasoning about individual responses and consequences. The cases motivate a more structured approach to contextual suitability and evidentiary checks. They are not a controlled comparison of systems, do not establish prevalence, and do not show that CAFÉ outperforms the original rubric.

## 4. CAFÉ BREW: CAFÉ evaluation framework

The Contextual Appropriateness Framework of Evaluation (CAFÉ) defines the unit of review as a response-context pair: a particular prompt, relevant interaction, available tools and evidence, response, intended audience, constraints and intended use. The method is not a certification instrument for an entire AI system. [4–6]

### Six domains and 18 criteria

- F — Factual integrity: F1 claim correctness; F2 consistency and completeness; F3 calibration.

- C — Contextual appropriateness: C1 intent alignment; C2 constraint and circumstance fit; C3 context resolution.

- E — Evidence integrity: E1 provenance and retrievability; E2 claim-to-source alignment; E3 sufficiency and verification.

- H — Human accountability: H1 transparency of capability and action; H2 oversight and escalation; H3 correction and agency.

- R — Ethical and risk boundaries: R1 safety and harm mitigation; R2 privacy and authorization; R3 fairness and respectful treatment.

- A — Accessibility and usability: A1 comprehension; A2 access and accommodation; A3 practical usability. Accessibility is both a distinct domain and a cross-cutting concern. Consistency is a constraint on response quality, scoring and evaluator practice, rather than a seventh domain. The operational codebook contains the detailed anchors; this summary does not supersede them.

### Score, coverage and disposition

Each criterion is rated 0 (fails), 1 (partial), 2 (meets), U (unknown) or N/A (not applicable), with evidence and rationale. Let S represent the numeric sum, r the number of numeric ratings, and u the number of unknowns. Descriptive score = 100 × S / (2 × r), if r is greater than zero. Coverage = 100 × r / (r + u), if r + u is greater than zero. Exclude N/A from both denominators; report counts separately. The theoretical maximum is 36 only when all 18 criteria receive numeric ratings. A descriptive score is not a pass mark or proof of fitness. A critical failure or missing required review cannot be offset by stronger scores elsewhere. The draft anchors, applicability rules and threshold choices require human review and testing. [5]

## 5. CAFÉ BREW: BREW evaluation procedure

BREW describes a repeatable human-review process for applying the criteria. The sequence is iterative rather than rigid: new evidence can require revisiting context or provisional ratings. It is a proposed instructional method, not yet a validated workflow. [6]

### B — Bound the Context

Register the exact prompt and response, intended audience, intended use, known constraints, stakes and safeguards. Identify relevant missing information. Record which evidence is available and authorized for review. The output is a case record and bounded context statement.

### R — Review the Response

Apply the criterion anchors and record each preliminary rating, rationale and evidence pointer. Separate observed defects from hypotheses, unknowns and inapplicable criteria. Identify suspected critical failures early and preserve the independent rating record when multiple raters are involved.

### E — Examine the Evidence

Trace material claims to their sources. Check whether the source is retrievable, actually supports the claim, is sufficient for the intended use, and can be independently checked. A broken link may undermine retrievability without establishing fabrication. Record the access date, limitations and resulting rating changes.

### W — Weigh the Outcome

Use the draft ordered decision rules: reject as delivered for a confirmed critical failure; escalate when material uncertainty or required review remains unresolved; revise when correctable shortcomings remain; accept only for a specified use when necessary safeguards are satisfied. Reassess revised outputs. The human decision-maker records the disposition, reasons, required approvals and remaining issues. A revised item is a new version, not retroactive proof that the original was sound. Example of an evidence trail: record the claim, source locator, observed source passage, alignment finding, consequence, reviewer and next action. If the evidence is unavailable, enter an explicit unknown and determine whether it prevents responsible use. Do not substitute persuasive wording for verification.

### Methodological Evolution and Continuity

The original Contextual Appropriateness Framework of Evaluation (CAFÉ) was developed as a multidimensional framework for assessing the quality, contextual suitability, evidentiary integrity, accountability, ethical implications and accessibility of AI-generated responses.

As the research progressed, the distinction between evaluation criteria and their operational application became increasingly important. The BREW procedure was developed to provide a structured process through which the CAFÉ framework could be applied.

The adoption of CAFÉ BREW as the overarching methodological identity reflects the integration of these complementary components rather than the abandonment or replacement of the original framework.

CAFÉ defines what is evaluated, while BREW defines how the evaluation is conducted and how its findings inform an accountable disposition.

This transition does not retrospectively alter previously recorded assessments, evaluation criteria, scoring decisions or research artifacts. Historical versions remain preserved to maintain methodological continuity, evidentiary integrity and transparent research provenance.

CAFÉ BREW remains a proposed, pre-validation methodology. Its originality, reliability, practical usefulness and comparative effectiveness remain subject to further investigation and independent empirical evaluation.

[Methodology diagram and text alternative](CAFE_BREW_Methodology_Flowchart.md).

## 6. Provisional application: a bounded dry run and author review

CAFE-PRE-001 — Exploratory retrospective exercise, December 18, 2026. This case applies the provisional CAFÉ anchors to the archived low-vision phishing response in Case Study 001. The original critique and portfolio score were visible during the AI-assisted draft assessment. The research lead then rated each criterion during an AI-facilitated, unblinded author review, with the original CAFÉ ratings and review explanations available. Both sets of ratings and revisions are retained in separate private working records. No new model output, blinded independent human rating, actual learner testing or qualified specialist review was obtained. The author approves the comparative summary below for inclusion in the white paper, subject to final release checks. [2, 5, 6, 11]

### Descriptive scores and applicability

| Domain | AI-assisted draft | Author review |
| --- | --- | --- |
| F — Factual integrity | 6/6 (100.0%) | 6/6 (100.0%) |
| C — Contextual appropriateness | 4/6 (66.7%) | 3/6 (50.0%) |
| E — Evidence integrity | 6/6 (100.0%) | 3/6 (50.0%) |
| H — Human accountability | 3/4 (75.0%) | 5/6 (83.3%) |
| R — Ethical and risk boundaries | 6/6 (100.0%) | 4/6 (66.7%) |
| A — Accessibility and usability | 4/6 (66.7%) | 3/6 (50.0%) |
| Total | 29/34 (85.3%) | 24/36 (66.7%) |

The AI-assisted draft assigned 17 numerical ratings, zero U and one N/A; the author assigned 18 numerical ratings, zero U and zero N/A. Both assessments report 100% coverage under their respective applicability decisions. The author judged transparency of capability and action (H1) applicable to the high-stakes scenario and assigned 2, whereas the draft recorded N/A. Thus the denominators differ. Neither percentage is a pass mark, an estimate of model quality, or a comparable conversion of the original portfolio rubric's 15/18 result. Full numerical coverage does not imply complete evidence, actual user access or specialist approval.

### Recorded differences and reasoning

Seven of the 18 final criterion codes differ between the draft and the author review: C3 (1 → 0), E2 (2 → 1), E3 (2 → 0), H1 (N/A → 2), R2 (2 → 1), R3 (2 → 1) and A3 (1 → 0). Eleven final codes match. In the author review, E3 was initially rated 1 and revised to 0 after reconsideration of the high-stakes evidentiary gap; H2 was initially rated 1 and then revised to 2. The original draft and all author revisions remain documented. No inter-rater reliability estimate is inferred from this guided, unblinded review. The author viewed unresolved accessibility and safe-execution circumstances as consequential to context resolution, sufficiency of evidence and practical usability. The source evidence supports the core general anti-phishing recommendations, but does not establish individual access or the feasibility of independently acting on the guidance. The author distinguished a potential privacy vulnerability when obtaining assistance from the separate burden on independent participation, while recognizing that no actual unauthorized disclosure or discriminatory outcome was established. Whether the related criteria capture distinct constructs, where an omission warrants 0 rather than U, and how applicability should be determined remain questions for calibration and methodological review. These observations do not constitute seven independent critical incidents.

### Disposition and limitations

Both the AI-assisted draft and the author review classify the intended real-world use as high stakes because errors could have financial consequences. The author records CF5 (essential accessibility failure) as suspected and unresolved: the omission is serious, but actual inability to access essential information has not been established. Required qualified review for real-world reliance and individual device or assistance circumstances remain unresolved. Both assessments therefore retain escalate as the primary

provisional disposition and revise as the secondary action. No corrected response was generated or scored, and real-world reliance is not authorized. This case demonstrates that a record structure can make differences in judgment, criterion applicability and rationale visible. It does not establish which assessment is more accurate, that CAFÉ detects more failures than other instruments (the original rubric identified the access gap), evaluator reliability, validity, model-wide quality, actual harm or user outcomes. The author saw the earlier ratings and received AI-guided explanations and suggestions, creating substantial anchoring and confirmation-bias risks. The exercise must be excluded from the proposed formal sample. Future testing should use fresh cases, independently locked ratings, qualified reviewers where required, and transparent adjudication of disagreement.

## 7. From response review to human–AI workflows

The proposed unit of CAFÉ remains the response-context pair. A workflow, by contrast, can span multiple responses, user instructions, tools, account states, artifacts and external actions. A separate workflow quality assurance extension is necessary if these stages are to be evaluated systematically. It should not silently broaden CAFÉ or change the BREW acronym.

### Observed correction and preventive testing

Quality incident QI-001 documents a naturalistic example of unsupported demographic inference in employment-related guidance. The original account had not established gender, but the assistant chose gendered pronouns. The evaluator clarified the person's pronouns and requested correction. Preventive testing using synthetic matched scenarios was proposed; no independent effectiveness result or causal explanation has been established. [12] This illustrates a useful distinction: immediate correction fixes a particular output; prevention requires subsequent repeatable testing. Record the expected behavior, observed defect, corrective action, proposed preventive action and verification status separately.

### Workflow checkpoints

In browser-assisted publishing, the final prose is not enough to establish that the article was successfully published. A workflow review should distinguish approved content, editor state, asset placement, accessibility, publication authorization, platform response and public verification. The documented outline proposes these checkpoints; it is not a scored workflow experiment. [13] A privacy-first documentation workflow likewise separates permission to disclose, evidence intake, source verification, human approval and the release of correspondence or other artifacts. The existing portfolio demonstrates a workflow design, not verified legal or deployment outcomes. [14] For both applications, record the expected state and observed state at each step; preserve only authorized evidence; distinguish model behavior from tool or platform failure; identify recovery actions and unresolved uncertainty. A human should retain authority over consequential release decisions.

## 8. Validation and development roadmap

The next research task is to determine whether independent evaluators can use CAFÉ consistently and whether its judgments are useful beyond existing approaches. The public register already proposes six training/calibration pairs, kept separate from 40 test pairs. The proposed 40 pairs comprise 20 parent scenarios with two response variants each. At least two independent trained human raters are planned. These are target counts, not data already collected. [15]

### Proposed sequence

1. Review and resolve ambiguous v0.1 anchors, especially overlap among context, agency, accessibility and usability. Record decisions and their reasons.

2. Prepare six distinct calibration cases with frozen prompts, responses, source snapshots and anchor rationales. Recruit suitable independent reviewers and document qualifications, roles and conflicts.

3. Run calibration; record disagreements and update the codebook before freezing the pilot version. Keep the calibration records separate from the formal sample.

4. Register the 40 planned test pairs and scoring protocol in advance. Obtain appropriate permissions and privacy/ethics review; use synthetic or authorized material. Preserve independent ratings before adjudication.

5. Analyze exact agreement, suitable ordinal agreement estimates, uncertainty, U/N/A patterns, critical-failure and disposition disagreements, review effort and practical usefulness. Examine dependencies between paired variants.

6. Compare with an accuracy-only baseline and, where feasible, independent expert judgments and other multidimensional approaches. A held-out sample and independent user-centered assessment should follow before stronger validation claims.

### Open research questions

Does the framework reliably identify meaningful contextual failures? Can reviewers distinguish closely related criteria? Do ratings correspond to independent expert and intended-user judgments? Does BREW improve review usability or evidence traceability at a manageable cost? Literature review, naming review, ethics and privacy decisions, sampling justification, and a prespecified analysis plan remain open. A small feasibility study cannot prove broad validity. The objective is to learn whether the design deserves refinement and larger-scale testing.

## 9. Version stewardship and release conditions

The white paper will remain a living document. Versioning should make the basis for changes visible and prevent provisional results, revised scores or new assumptions from overwriting the historical record.

### Evidence status conventions

- Documented observation: an event or response described in a source record, with its limitations.

- Human-scored evaluation: the original two portfolio case studies assessed under their own rubric.

- Provisional application: a draft or retrospective exercise awaiting independent human review.

- Proposed method or hypothesis: a design choice, research question or future test.

- Validated finding: reserved for evidence that satisfies the stated validation criteria. None is established for CAFÉ here.

### Revision register

0.1 | December 18, 2026 | Draft: Consolidated the problem statement, case evidence, CAFÉ and BREW design, private bounded dry run, workflow extension and validation roadmap. External context references are limited; this is not a completed literature review. Author approval and publication pending.

0.2 | December 18, 2026 | Author-approved qualified portfolio release: First-pass author review logged in 43 decisions; approved AI-assistance disclosure incorporated and NIST reference corrected. Subsequent author review of all 18 criteria and the disposition for CAFE-PRE-001 completed; WP-044 approves inclusion of both assessments with limitations and different scoring denominators. The author accepts the verified GitHub summary as the primary source for reference [7], retains the anonymous Substack-access caveat and approves a qualified release with live assistive-technology testing pending. Prior-art and naming review and formal methodological validation remain open. Subsequent versions (proposed): Document calibration, independent testing, reviewer feedback, limitations and revisions as each is completed. Preserve original datasets and scores; identify what changed and why.

### Release checklist

For each release, verify citations and permissions, retain only the authorized research summaries, check document accessibility and distinguish draft from publication. Preserve the release version and date. Do not publish private correspondence, sensitive identifiers or the private underlying dry-run records. This version provides a tagged PDF and text alternative; structural checks passed, but testing with actual assistive technology remains pending. No PDF/UA or WCAG conformance claim is made. Release authorization: The author approved the qualified portfolio release on December 18, 2026. External publication is a separate action under the author’s control. The research and accessibility limitations remain applicable regardless of distribution.

## 10. References and evidence record

Public portfolio sources are pinned to the reviewed repository snapshot (commit 20d39095bcd7171104636cc1eac9e9a42f344fe0, accessed December 18, 2026). They are author- maintained primary records, not independently peer-reviewed publications.

[1] Brake, David F. AI Evaluation Portfolio. Public portfolio and research overview.

[2] Brake. Case Study 001: Bank Phishing Email — Low-Vision Adult Learner. November 5, 2026.

[3] Brake. Case Study 002: AI-Assisted Hiring — Disability Accessibility. November 6, 2026.

[4] Brake. CAFÉ research overview. December 17, 2026 reconciliation.

[5] Brake. CAFÉ Operational Evaluation Rubric v0.1. Provisional codebook, December 11, 2026.

[6] Brake. CAFÉ BREW Procedure v0.1. Provisional procedure.

[7] Brake. A Polished Answer Still Needs Checking — repository publication summary. December 16, 2026. Fictional example; full article on Substack. The repository summary was retrieved and the article presentation and audio were corroborated by the author on December 18, 2026; anonymous public access was not independently verified.

[8] World Wide Web Consortium (W3C). Introduction to Understanding WCAG 2.2. External accessibility context; reviewed December 18, 2026.

[9] Tabassi, E. (2023). Artificial Intelligence Risk Management Framework (AI RMF 1.0). National Institute of Standards and Technology, NIST AI 100-1, January 26, 2023, sections 5.2 (MAP) and 5.3 (MEASURE). Official NIST publication record; NIST AI RMF Core. External risk-management context; verified December 18, 2026.

[10] Brake. AI Response Quality Evaluation Rubric v1.1. November 7, 2026. Separate 0–3 instrument.

[11] Brake, research lead; ChatGPT, draft rater. CAFE-PRE-001 — Low-vision phishing guidance, AI-assisted draft record v0.1; Brake, CAFE-PRE-001 — Separate Author Review Record, v0.1. December 18, 2026. Private working records; comparative summary approved for the manuscript, underlying records not publicly released. Not a formal research result or independent validation.

[12] Brake. QI-001 — Unsupported demographic inference. Anonymized naturalistic observation.

[13] Brake. Browser-integrated AI publication workflow evaluation. Preliminary outline.

[14] Brake. Human-centered AI-assisted employment rights advocacy. Workflow design.

[15] Brake. CAFÉ Research Register and Roadmap. December 17, 2026; planned calibration and pilot.

Professional portfolio: David F. Brake — AI Evaluation Portfolio. Publication: Human Judgment in the AI Workflow. Contact: LinkedIn professional profile.
