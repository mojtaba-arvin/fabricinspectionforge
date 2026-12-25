# Product Scope

## Product domain

FabricInspectionForge focuses on inline computer-vision inspection for textile production, detecting and classifying fabric defects while preserving inspection evidence and quality-trend context.

## Capability areas under consideration

These are capability categories, not claims of implemented functionality:

- **Fabric inspection:** evaluate visual evidence from textile production against a declared inspection scope.
- **Defect localization:** identify candidate regions of interest in the fabric image or inspection evidence.
- **Defect classification:** associate candidate defects with a defined textile-specific taxonomy.
- **Evidence preservation:** retain the source image, relevant region, classification context, and review outcome.
- **Quality trends:** summarize reviewed defect patterns across production lots, materials, or time periods where context is available.
- **Human review:** support confirmation, correction, and disposition by accountable quality personnel.
- **Uncertainty handling:** make low-quality imagery, ambiguous defects, and unsupported categories explicit.

## Domain boundaries

The initial domain is textile and fabric production. The following details require discovery:

- Which fabric types, materials, weaves, finishes, and production stages are relevant.
- Which defect categories are meaningful and how severity is defined.
- Whether inspection is inline, at a production checkpoint, or both.
- How production speed, lighting, fabric motion, texture, and surface variation affect interpretation.
- Which quality records and production context are required to make inspection evidence actionable.

## Exclusions and non-goals

The current concept does not establish:

- A general-purpose machine-vision platform for arbitrary industrial assets.
- A particular camera, sensor, lighting setup, edge device, or image-acquisition protocol.
- A particular computer-vision model, training method, provider, or inference runtime.
- Autonomous machine control, line stoppage, material rejection, or process-parameter changes.
- A complete quality-management or manufacturing-execution system.
- Guaranteed detection of every defect or universal support for all fabric types and production conditions.
- A specific storage, deployment, distribution, or release model.

## Human decision boundary

Inspection results are evidence for quality review. Qualified production and quality personnel remain responsible for confirming defect classifications, determining severity, deciding material disposition, and authorizing process changes. The concept does not independently control production equipment.

## Evidence and validation boundary

Defect detection must be evaluated on representative fabric samples with reviewed annotations and production context. Evaluation should distinguish defect localization, classification, severity, false positives, false negatives, image quality, and variation across materials and operating conditions.

This document records product scope only. It does not select architecture, implementation, cameras, models, providers, integrations, storage, deployment, or release decisions.
