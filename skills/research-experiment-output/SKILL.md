---
name: research-experiment-output
description: >
  Define, organize, inspect, and accept research experiment outputs, including
  training logs, validation records, figures, checkpoints, manifests, and
  independent reports. Use for formal training, prototype analysis, CPU
  diagnostics, and source audits. Does not authorize starting experiments,
  changing experiment protocols, deleting files, or modifying running jobs.
metadata:
  version: "1.3.0"
---

# Research Experiment Output

数据完整、权重精简、报告独立、图表统一、按需扩展。

## 1. Scope and authority

This Skill governs experiment-output requirements and delivery acceptance. It does not independently authorize training, evaluation on a held-out test set, checkpoint migration, process interruption, file deletion, or changes to experiment configuration.

Before acting:
1. Read the project's `AGENTS.md`, experiment-management rules, applicable templates, and experiment preregistration.
2. Identify the task type: formal training, prototype/feature analysis, CPU diagnostic, source audit, inference-only evaluation, or report-only task.
3. Confirm the approved scope, data version and split, patient/group isolation, resource budget, metrics, and required artifacts.
4. Resolve conflicts using the precedence rules below.

### Rule precedence

Apply the most specific valid project instructions in this order:
1. Explicit user authorization and constraints for the current task.
2. Current project `AGENTS.md` and maintained project policies.
3. Experiment-specific preregistration and approved protocol.
4. This Skill's general requirements.
5. Suggested defaults in references.

A higher-level instruction does not silently authorize a destructive or externally consequential action if that action still requires explicit approval. If two controlling project documents conflict, do not invent a resolution: report the conflict and ask for a decision when it affects execution or result validity.

Apply new requirements prospectively. Do not retroactively alter completed or running experiments, rewrite their selection rules, fabricate missing metrics, interfere with their processes, or clean up historical artifacts. Existing experiments are audited against the protocol that governed them.

## 2. Evidence and integrity requirements

- Distinguish **planned**, **executed**, **observed**, **inferred**, and **not verified** information.
- Record failures, missing data, negative results, deviations, and incomplete runs.
- Never fill missing values with zero, interpolation, fabricated estimates, or unmarked approximations.
- Do not use the test set for model selection, tuning, or training supervision. Evaluate it only under the project's approved final-test procedure.
- Preserve patient-level or other group-level isolation as defined by the project.
- A successful process exit, checkpoint save, or report-generation command is not by itself proof that the experiment or result is valid.
- Do not claim reproducibility, independence, statistical significance, generalization, or completion beyond the available evidence.

## 3. Initialization and checkpoint policy

**The experiment's registered initialization strategy is authoritative. Do not impose one universal initialization strategy on every experiment.**

Before a new experiment, read the project's initialization/seed policy and record the selected strategy in the preregistration or run manifest. Choose the strategy according to the experimental question:

| Experiment type | Default initialization logic |
|---|---|
| Independent method or independent baseline | Load only the registered official/pretrained backbone weights; initialize task-specific heads and newly introduced task parameters according to the method definition; create a fresh optimizer and scheduler. |
| Training-strategy or loss ablation | Branch each controlled comparison from the same approved common checkpoint, with identical data split, initialization, training budget, and other controlled conditions. |
| Additive module experiment | Reuse only old parameters that are structurally compatible and semantically applicable; initialize new module parameters independently using the registered method. |
| Major architecture change | Reassess compatibility and define a new initialization plan; do not force-load incompatible parameters merely to maximize reuse. |
| Resume of the same run | Resume only from a checkpoint proven to belong to the same run and approved resume protocol. Verify run identity, source, configuration, data split, epoch/step continuity, and relevant hashes. |

Additional requirements:
- Do not transfer optimized task parameters, prototypes, optimizer state, or scheduler state across experiments unless the registered protocol explicitly requires it.
- A common checkpoint used to control an ablation is not automatically equivalent to uncontrolled cross-experiment inheritance. Record its origin and why it is the correct shared starting point.
- Record loaded, skipped, newly initialized, and reset parameter groups. Record optimizer and scheduler initialization separately.
- Fix and record all relevant random seeds and random generators according to the project policy. If deterministic execution is unavailable or raises errors, record the deviation.
- Record checkpoint provenance and SHA-256 where required by the project.
- Never overwrite a source checkpoint. Write derived checkpoints to a new, run-specific path.
- A seed value such as 42 is a project default only when the current project policy or preregistration says so. Multi-seed studies must follow the registered seed list; do not silently reduce them to one seed.

For Medical-WSSS-specific rules, read `references/medical-wsss.md`. For general initialization and checkpoint recording, read `references/initialization-and-checkpoints.md`.

## 4. Output requirements by task type

Load only the relevant reference:
- Formal training: `references/training-records.md`.
- Medical-WSSS: `references/medical-wsss.md`.
- Report structure: `references/report-template.md`.
- Initialization or checkpoint audit: `references/initialization-and-checkpoints.md`.

General requirements:
- Each run/seed must be independently identifiable.
- Preserve original logs and configuration provenance.
- Keep outputs sufficient to reconstruct what ran, on which data, with which code and environment, and how the reported result was selected.
- Do not create training curves or weights for tasks that did not train a model.
- Do not impose formal-training artifacts on a lightweight diagnostic when they add no evidentiary value; retain the actual statistics, commands, and source paths needed to reproduce it.

## 5. Acceptance before declaring an experiment complete

Check the artifacts required for that task type and compare them against the run manifest, raw logs, tables, model files, and report.

At minimum, report:
- What was expected and what was actually produced.
- Missing, incomplete, failed, or inconsistent artifacts.
- Whether the best checkpoint can be loaded and evaluated under the registered protocol.
- Whether the registered endpoint was evaluated separately from the selected best checkpoint.
- Whether downstream dependencies remain.
- What was not checked.

Do not declare an experiment fully accepted when required evidence is missing. Use an explicit state such as `complete`, `incomplete`, `failed`, `not evaluated`, or `pending review`, with a short reason.

## 6. File cleanup and mutation boundary

The existence of this Skill or completion of an experiment does not grant permission to delete files.

Only perform cleanup when:
1. The applicable project policy permits it.
2. Required logs, tables, figures, reports, and final checkpoints are verified.
3. The selected model and registered endpoint have been evaluated as required.
4. No downstream task depends on the files.
5. The user has authorized the deletion operation when explicit authorization is required.

When uncertain, retain files and report the proposed cleanup list instead of deleting them.

## 7. Reporting

Use the project template when one exists. Otherwise use the default structure in `references/report-template.md`. Adapt the structure to the task; do not force training sections into a source audit or CPU-only diagnostic.

For multi-seed experiments, keep each run's report and artifacts independent, then create an aggregate report only after the registered runs have been accounted for. Report per-seed values and aggregate statistics with the actual number of completed runs. Do not silently omit failed or missing seeds.

Keep the report concise but reproducible. Include exact paths and executable commands when available. Preserve uncertainty and limitations that affect interpretation.

## 8. Final cross-check

Before delivery, reconcile:
- Run manifest and preregistration.
- Raw logs and per-epoch tables.
- Figure points and plotted values.
- Best-checkpoint update history and selected checkpoint.
- Registered endpoint result.
- Checkpoint provenance and hashes.
- Reported metrics and their aggregation protocol.
- Actual artifact paths and reproduction commands.

If any mismatch remains, identify it explicitly rather than silently correcting the record.
