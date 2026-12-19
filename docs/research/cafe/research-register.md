# CAFÉ BREW — Research register and roadmap

**Updated:** December 17, 2026  
**Design:** CAFÉ BREW integrates the CAFÉ evaluation framework v0.1 and BREW procedure v0.1, both provisional. This register organizes existing proposals; it does not record completed experiments.

## Current status

| Component | Status established by the reviewed records |
|---|---|
| Framework specification | Preliminary reconstructed v0.1 available |
| Operational rubric | Six domains and 18 anchored criteria documented; detailed design choices await research-lead review |
| BREW procedure | Four-step draft documented; naming and usability tests pending |
| Criterion rating sheet | Blank 18-row template available |
| CAFÉ independent ratings / reliability / validity | No completed results established |
| Literature and naming review | Preliminary leads; comprehensive review and clearance pending |
| Professional manuscript | Working title and outline; no submission or peer review established |
| Site / GitHub relationship | Separate working surfaces; no automatic synchronization established |

## Calibration and feasibility plan

Retain the [original operational proposal](CAFE_Operational_Evaluation_Rubric_v0.1.md): **six training/calibration response-context pairs kept separate from 40 test pairs**. The proposed test sample comprises 20 parent scenarios with two response variants each; six low-, seven moderate- and seven high-stakes parent scenarios. These are target counts, not collected data.

| Milestone | Required record | Status |
|---|---|---|
| Review v0.1 choices | Decisions on criterion overlap, anchors, stakes, safeguards and sampling | Pending |
| Prepare calibration | Six frozen cases, source snapshots and anchor rationales | Not established as completed |
| Recruit independent evaluators | Qualifications, training, conflicts and reviewer roles | Pending |
| Run calibration and revise | Independent records, disagreement analysis and dated revisions | Pending |
| Freeze pilot version and protocol | Method version, case manifest, sampling and analysis plan | Pending; v0.2 is a proposed future milestone |
| Collect pilot ratings | At least two independent trained raters, locked before discussion | Pending |
| Adjudicate and analyze | Original and adjudicated records; exact agreement, ordinal agreement estimates and uncertainty | Pending |
| Compare independent judgments | Accuracy-only baseline and independent domain-qualified review | Pending; mark validity question untested if expert panel unavailable |
| Refine and validate separately | Versioned revisions and a held-out sample with justified size | Pending |

Agreement from two AI systems is a diagnostic observation, not independent human-rater agreement or evidence verification. Never calculate reliability from adjudicated consensus in place of the original independent records. Report U/N/A patterns and eligible denominators alongside numeric agreement.

## Candidate cases and prompt registration

| Candidate material | Existing evidence | CAFÉ status |
|---|---|---|
| [Low-vision phishing](../../../test-cases/TC-001-bank-phishing-low-vision.md) | Completed portfolio evaluation, 15/18 under its own rubric | Candidate for new CAFÉ ratings; no score conversion |
| [ADA timed assessment](../../../test-cases/TC-002-ai-hiring-accessibility.md) | Completed portfolio evaluation, 13/18 under its own rubric | Candidate for new CAFÉ ratings; no score conversion |
| Beyond AI Slop | Named candidate in preliminary specification | Original artifacts, exact scope and CAFÉ testing pending |
| Claude batch-workflow evaluation | Named candidate in preliminary specification | Preserve distinction between response evaluation and workflow evaluation; controlled results pending |
| When the Source Disappears | Draft source-provenance/digital-equity case identified at handoff | Requires original artifacts and claim-level verification; private correspondence is excluded |
| [QI-001 — Unsupported demographic inference](../../quality-incidents/QI-001-unsupported-demographic-inference.md) | Public anonymized naturalistic observation and proposed regression design | Additional candidate calibration/regression material; effectiveness untested |

These candidates do not establish that the six calibration pairs have been prepared or run. Keep case identifiers and test-prompt identifiers separate from the existing TC-001/TC-002 numbering.

Use the [case template](record-templates.md) to register each exact prompt, relevant conversation context, model/version, settings if available, response, collection date and evidence snapshot. Preserve prompt versions and mark missing or reconstructed artifacts explicitly. No synthetic prompt or illustrative result in the codebook is an empirical finding.

## Literature-review notes

The imported codebook contains initial references to HELM, Guidelines for Human-AI Interaction, the NIST Generative AI Profile, and ordinal observer agreement. These are **research leads**, not a completed systematic review or evidence that CAFÉ's design is validated. This reconciliation does not independently re-verify those publications.

Before relying on a paper, record the primary publication, exact bibliographic details, source access date, study unit, sample, rater design, findings, methodological limits and practical implication for CAFÉ.

| Search area | Questions to resolve |
|---|---|
| Rubric validation | What evidence establishes the intended construct and criterion boundaries? |
| Evaluator calibration | Which training and anchor procedures improve consistent application without concealing disagreement? |
| Inter-rater consistency | Which agreement estimates fit ordinal scores, nominal outcomes, rare failures and clustered scenarios? |
| Contextual appropriateness | How are intended use, constraints and actual consequences operationalized? |
| Human accountability | How are decision ownership, correction and escalation evaluated? |
| Evidentiary integrity | How are provenance, source alignment, sufficiency, uncertainty and access distinguished? |
| Accessibility | How are comprehension, accommodation and practical action tested with intended users? |

A review log should contain: query and database, search date, inclusion/exclusion rule, primary-source link, disposition, reason, verified passage, limitations and CAFÉ implication. Preserve negative or conflicting findings. Skip weak matches.

## Naming-collision register

The specification mentions **Conversational Agents Framework for Evaluation** and **Compound-AI Factorial Evaluation** as possible CAFE collisions. They remain **unverified leads**, not confirmed findings or a clearance conclusion. CAFÉ BREW and any workflow-extension name also require review.

| Record field | Required content |
|---|---|
| Candidate name / acronym | Exact spelling, accents and expansion |
| Search record | Query, source/database and date |
| Evidence | Primary-source link, exact usage, field and publication date |
| Finding | Confirmed overlap, possible overlap, unrelated use or unresolved |
| Decision | Retain, qualify or rename; rationale and decision owner |

Do not describe the name as original, unique or legally cleared on the basis of this register.

## Unresolved questions

| Question | What would resolve it | Status |
|---|---|---|
| Do the 18 criteria measure distinct, useful constructs? | Expert review, overlap analysis and test disagreements | Open |
| Is equal criterion weighting appropriate across different applicability profiles? | Pilot profiles, coverage analysis and intended-use justification | Open |
| Can evaluators distinguish 0 from U consistently? | Calibration cases with unavailable evidence and demonstrated omissions | Open |
| Are critical flags and disposition rules applied consistently? | Locked independent ratings and adjudication rationales | Open |
| Does BREW improve evaluator usability or consistency? | Separate usability study and documented comparison | Open |
| Does CAFÉ add useful detection beyond accuracy-only review? | Independent baseline and qualified judgments, with misses and false alarms | Open |
| Are names and positioning sufficiently distinct? | Documented literature/naming review | Open |
| Does sustained responsible human–AI collaboration support independent intellectual judgment? | A separately designed study with measures and independent evidence | Hypothesis only |
| Is a workflow-level extension needed? | Separate scope and method review; preserve response-context scope | Provisional proposal |

The research lead owns decisions on method revisions. Individual evidence retrieval or review actions receive named owners in actual case records, rather than invented assignments here.

## Professional-paper material

Working conceptual-paper title from the specification: *Beyond Factual Accuracy: A Contextual Appropriateness Framework for Human-Centered Artificial Intelligence Evaluation*.

Proposed outline:

1. Problem and scope: why a response must be assessed in context.
2. Related research and naming: verified primary sources and limits of the review.
3. Framework: unit of analysis, six domains and 18 criteria.
4. BREW procedure: context, response, evidence and accountable outcome.
5. Methods: proposed calibration, pilot, comparisons, privacy and analysis.
6. Findings: leave explicitly pending until actual data exist; a conceptual paper must identify itself as such.
7. Limitations: reconstruction, sampling, construct overlap, applicability, human judgment and lack of validation.
8. Discussion: implications supported by evidence, future research and responsible use.
9. Human responsibility, AI-assistance disclosure, references and version history.

The independent-intellectual-judgment question is a separate possible second paper. Do not present increased autonomy or judgment as an observed result. Venue selection, current submission requirements and publication authorization are separate decisions.

## Publication and ongoing updates

Use the [summary template](record-templates.md) to prepare a concise GitHub, LinkedIn, Substack or manuscript summary grounded in a specific version and evidence record. Label proposals, observations and experiments explicitly. Drafting a summary does not send or publish it.

For each method change, record the date, changed criteria, rationale, evidence, approval status and effect on prior ratings in the [decision record](reconciliation.md) or a linked future changelog entry. Preserve original ratings; a new response or method version needs an explicitly linked assessment.

[Return to portfolio home](../../../README.md) · [Return to CAFÉ research overview](../cafe.md)

<picture>
  <img src="../../branding/portfolio-filigree.svg" alt="" width="1200" height="60">
</picture>


## Primary integrative research question — December 19, 2026

Author-authorized recording under RIP-001:

> Does CAFÉ BREW provide measurable value beyond existing AI evaluation methodologies by integrating contextual appropriateness, evidentiary integrity, practical accessibility and accountable human disposition?

Status: open research question, not a finding or novelty claim. Proposed investigation: compare accuracy-only review, multidimensional CAFÉ criterion review without BREW, and integrated CAFÉ BREW using matched frozen response-context pairs, independent locked ratings and independent reference judgments. Prespecify consequential failure detection, false alarms, disposition appropriateness, evidence traceability, agreement and evaluator effort. Six separate calibration pairs and 40 test pairs across 20 scenarios remain proposed, not collected. Treat the pilot as feasibility evidence; broader comparative claims require justified comparator selection, adequate sample size and replication. Full protocol and release require separate approval. CAP-03 hold remains active; historical artifacts and scores unchanged.


## RP-AD-001 — Research prioritization (December 19, 2026)

Author approved deferring substantive white paper v0.3 development, preserving v0.2 and maintaining necessary corrections. See [Experimental Research Protocol v0.1](experimental-research-protocol-v0.1.md) for exact approval and provisional decision register. No change to adopted principles, historical scores or CAP-03 hold; no testing authorized.
