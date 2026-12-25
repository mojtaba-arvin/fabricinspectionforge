# Product Discovery and Validation

## Discovery objective

Determine whether textile manufacturers have a distinct need for inline fabric-defect inspection with reviewable image evidence and quality-trend context, and which defect categories, production conditions, and acceptance criteria matter in practice.

## Candidate users and workflows

Candidate roles include production supervisors, quality-control inspectors, manufacturing engineers, and plant quality managers. Their responsibilities, purchasing roles, and operational constraints remain hypotheses.

Representative workflows to investigate:

- Inspect fabric during a defined production stage.
- Identify and classify visible fabric defects.
- Review an image region and confirm or correct a candidate classification.
- Record defect severity and material disposition under facility policy.
- Track recurring defects by material, production lot, or operating context.
- Investigate quality trends and communicate findings to production teams.

## Product and domain questions

### Fabric and defect taxonomy

- Which fabric types, materials, weaves, finishes, and production stages are in scope?
- Which defect categories are most important to detect?
- How are defect severity and accept/reject thresholds currently defined?
- Which defects are visually similar but operationally different?
- How are new or previously unseen defect types handled?

### Production and image context

- At what point in production is inspection most useful?
- What line speeds and operating conditions affect image quality?
- How do lighting, motion, texture, folds, and surface variation affect inspection?
- What production metadata is necessary to interpret an inspection result?
- What inspection latency and review burden can the process tolerate?

### Evidence and human review

- What image or region evidence is required to confirm a defect?
- Who may correct a classification and how is that review recorded?
- What happens when an image is ambiguous or a defect category is unsupported?
- Which material-disposition and process decisions must remain human-controlled?
- How should repeated or correlated detections be grouped for review?

## Validation dimensions

1. **Defect coverage:** declared categories are evaluated using representative, reviewed samples.
2. **Localization quality:** candidate defect regions correspond to the annotated visual evidence.
3. **Classification quality:** defect labels match reviewed ground truth and distinguish visually similar categories.
4. **Severity consistency:** any severity assessment follows an agreed quality-team definition.
5. **False-positive burden:** unnecessary alerts do not overwhelm inspection and production teams.
6. **False-negative risk:** missed defects are measured by category and operational consequence.
7. **Production robustness:** results remain understandable across relevant fabrics, lighting, motion, and line conditions.
8. **Evidence traceability:** reviewers can inspect the image and context behind each result.
9. **Human disposition:** material rejection and process changes remain under accountable quality/production authority.

No numeric acceptance threshold is set here. Thresholds require representative production samples, reviewed labels, and agreement on the cost of false positives and false negatives.

## Open questions

- Which textile segment and fabric types should be validated first?
- Which defect categories create the greatest quality or operational impact?
- What representative annotated dataset can be lawfully used?
- Which inspection stage and line conditions are most important?
- What level of false-positive and false-negative burden is acceptable?
- How much human review is practical during production?
- What evidence is required before any accuracy or quality-improvement claim is made?

This document records discovery questions and validation dimensions only. It does not create an implementation order, architecture decision, or release commitment.
