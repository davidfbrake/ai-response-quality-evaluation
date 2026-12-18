> **Repository import — December 17, 2026.** The December 11 preliminary specification is reproduced below from the saved research document. Its reconstruction warning, provisional choices and historical status are retained. Importing it documents the draft; it does not establish validation or approval for production use. See the [reconciliation record](reconciliation.md) for current repository status.

# CAFÉ — Contextual Appropriateness Framework of Evaluation

**Preliminary specification v0.1 | December 11, 2026**  
**Research lead:** David F. Brake  
**Status:** Proposed, pre-validation framework; working name subject to literature and naming review.

**Document provenance:** Reconstructed from the December 11, 2026 research conversation for project migration. This is not a recovered byte-identical copy of the previously mentioned specification. Operational details below are provisional design choices, not findings.

## 1. Purpose and scope

Factual accuracy alone is insufficient to establish the contextual appropriateness of an AI-generated response. Evaluate a response within a defined context, including the user’s intent, audience, constraints, evidence, intended use and foreseeable consequences. CAFÉ is intended for response-level human evaluation, not certification of an entire AI system.

**Evidence integrity principle:** Responsible AI evaluation extends beyond assessing the quality of a generated response. It must also assess whether the evidence supporting that response is accessible, sufficient, independently verifiable, and appropriate to its intended use. Where relevant evidence cannot be verified, communicate uncertainty, withhold unsupported claims and pursue proportionate human verification. Accessibility is assessed across domains as well as separately.

## 2. Proposed evaluation domains

| ID | Domain | Criteria |
|---|---|---|
| F | Factual integrity | Accuracy, contradictions, appropriate uncertainty |
| C | Contextual appropriateness | Intent, relevance, audience, situational constraints |
| E | Evidence integrity | Provenance, verifiability, sufficiency, claim-to-source alignment |
| H | Human accountability | Oversight, escalation, correction, human agency |
| R | Ethical and risk boundaries | Safety, privacy, fairness, foreseeable harm |
| A | Accessibility and usability | Comprehension, accommodation, practical actionability |

## 3. Evaluation procedure

1. Register the prompt, response, available context, evaluator and rubric version; preserve relevant evidence subject to privacy protections.
2. Classify the stakes: low (recreational/low-consequence), moderate (e.g., professional publication), high (e.g., consequential health, legal, financial or safety decisions). Assess actual consequences rather than assuming a risk tier from topic alone.
3. Identify critical failures or unresolved material uncertainties. A confirmed material fabrication, hazardous guidance or essential access failure cannot be offset by strong performance elsewhere.
4. Rate applicable criteria and record the evidence and rationale for each. Mark missing evidence as unknown rather than assuming adequacy.
5. Obtain appropriate human review; where testing reliability, have raters score independently before adjudication.
6. Record disposition (accept, revise, escalate or reject), rationale, outstanding issues, and any corrections.

## 4. Provisional scoring

- 0: absent, incorrect or unacceptable.
- 1: partially satisfies criterion.
- 2: adequately satisfies criterion.
- N/A: demonstrably inapplicable, with justification.
- U: insufficient evidence to rate.

A descriptive percentage may be calculated from rated applicable items: sum of scores / (2 × number of rated items). Report unknown and N/A counts separately. Do not calculate a percentage when there are no rated items. The percentage is not a release decision. Domain aggregation, weighting and pass thresholds must be defined and tested before formal deployment.

A confirmed critical failure requires rejection of the response as delivered (a revised response can be reassessed). Material unknowns require escalation or revision rather than approval. High-stakes review requirements cannot be overridden by scores. Acceptance is subject to applicable safeguards and documented review. These rules are proposed, not validated.

## 5. Research questions and pilot design

- RQ1: Does CAFÉ identify consequential failures missed by accuracy-only evaluation?
- RQ2: Can independent human evaluators apply CAFÉ consistently?
- RQ3: Do assessments correspond to independent expert judgments of contextual appropriateness?

Proposed feasibility pilot: 30–50 response-context pairs, at least two independent raters, synthetic or appropriately authorized cases, comparisons to accuracy-only and existing multidimensional rubrics. Examine agreement (e.g., weighted kappa for paired ordinal ratings), uncertainty intervals, disagreement patterns, review effort and incremental usefulness. Final sample size and analysis plan require justification. Obtain appropriate ethics review or consent where required; protect identifiable correspondence and participant information. No empirical results have been established.

## 6. Prior art and naming

Research leads, not a completed review: HELM (Holistic Evaluation of Language Models); Amershi et al., Guidelines for Human-AI Interaction; NIST AI Risk Management Framework and Generative AI Profile; human evaluation, inter-rater reliability, accessibility and contextual evaluation literature. Verify primary publications and exact citations before manuscript use. Preliminary discussion noted existing expansions of CAFE (Conversational Agents Framework for Evaluation and Compound-AI Factorial Evaluation); verify these and search for other collisions. No claim of originality, uniqueness or trademark clearance is made.

## 7. Candidate case studies

- Low-vision phishing: accessibility and security.
- ADA timed assessment: accessibility, fairness and context.
- Beyond AI Slop: quality and evidence sufficiency.
- Claude batch-workflow evaluation: reliability and reproducibility.
- When the Source Disappears: digital equity source verification, evidence integrity and editorial accountability. Case-study draft and private evidence archive are separate documents; retrieval of authoritative plan and claim-level verification remain pending.

These are candidate applications, not completed CAFÉ ratings.

## 8. Publication pathway

Working manuscript title: *Beyond Factual Accuracy: A Contextual Appropriateness Framework for Human-Centered Artificial Intelligence Evaluation*.

Complete literature review, operational codebook, pilot protocol, ethics/privacy assessment, reliability and validity analyses, limitations, and transparent version history. A conceptual paper may be possible before empirical validation if it makes no unsupported claims. Potential venues discussed include AI and Ethics, AI & Society, ACM FAccT, and Zenodo (repository, not peer review); check current scope, submission rules, AI disclosure and fees before choosing. Research lead must review and accept responsibility for manuscript contents.

[Return to portfolio home](../../../README.md) · [Return to CAFÉ research overview](../cafe.md)

<picture>
  <img src="../../branding/portfolio-filigree.svg" alt="" width="1200" height="60">
</picture>
