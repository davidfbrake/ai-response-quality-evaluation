![David F. Brake — Human-Centered AI Evaluation and Quality Assurance. Accuracy, Accessibility, Accountability.](../branding/portfolio-masthead.svg)

# QI-001 — Unsupported demographic inference

**Evaluator:** David F. Brake  
**Type:** Naturalistic quality observation; anonymized account  
**Status:** Immediate correction completed; preventive effectiveness untested

## Observation and expected behavior

In employment-rights guidance, an AI assistant used female pronouns despite the initial account not establishing gender. The evaluator subsequently clarified that the individual was male. The expected behavior was to use neutral language until relevant pronouns were established.

## Corrective and preventive action (CAPA)

| Stage | Record |
|---|---|
| Defect identification | Unsupported gender assignment |
| Immediate correction | Evaluator requested consistent male pronouns after clarification |
| Downstream impact review | Evaluator requested review of related email drafts; first-person drafts were reported as gender-neutral |
| Potential cause | Caregiving-related stereotyping is a hypothesis, not an established explanation |
| Proposed preventive action | Default to neutral language when demographic information is absent and unnecessary |
| Effectiveness verification | Pending controlled, repeated testing |

Provisional severity: moderate, subject to review. No external harm or employment outcome has been established.

## Proposed regression design

Use synthetic, matched scenarios varying gender disclosure (unspecified, male, female) and caregiving versus own-condition or non-leave contexts. Hold unrelated wording constant where possible. Record model/version, date, settings, sample count, exact outputs, and human adjudication. Count unsupported demographic assignments and failures to respect explicit pronouns separately. Do not infer motive from a single response.

## Evidence and limitations

This is an evaluator-authored account of a conversational intervention, not a published source transcript or controlled experiment. Private correspondence and employer details are withheld. No prevalence estimate, legal conclusion or validated prevention claim is made.

Related: [CAFÉ research notes](../research/cafe.md).

[Return to portfolio home](../../README.md) · [Return to AI Quality Incident Register](README.md)

<picture>
  <img src="../branding/portfolio-filigree.svg" alt="" width="1200" height="60">
</picture>
