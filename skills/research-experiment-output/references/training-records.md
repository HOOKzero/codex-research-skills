# Formal training records

Use for formal model training when the project protocol requires complete per-epoch evidence.

## Before training

Register:
- Experiment/run identity and seed.
- Dataset version, split and patient/group isolation.
- Model/code version and initialization strategy.
- Optimizer, scheduler, batch size, effective batch size and training budget.
- Validation protocol, primary metric, direction, tie-breaking rule and registered endpoint.
- Environment, device, dependencies and reproduction command.

## Required records

- `run_manifest.json`: configuration, seed, data version/split, code commit, environment, device, initialization/checkpoint provenance, selection rule, endpoint and reproduction command.
- `train.log`: unmodified original training output.
- `training_log.csv`: one row per epoch, including total loss, each actually enabled loss, learning rate and required validation metrics.
- `best.csv`: each best-checkpoint update, including epoch, metric, direction, protocol and prediction method.
- `final_val_score.txt`: selected best checkpoint's validation result.
- A separate registered-endpoint result, even if it is the same epoch as the best checkpoint.
- Only the final required checkpoint(s), after acceptance and authorized cleanup.

Missing values remain empty and are explained. Never fabricate missing epochs or smooth/interpolate/downsample recorded values to imply complete measurements. If epochs are missing, mark the run incomplete.

## Curves

Generate curves from the per-epoch table, not manually transcribed values. Show measured points with markers; connect only consecutive observed points; break lines at missing epochs. Identify the selected best epoch and, where useful, the registered endpoint. Do not smooth or interpolate.

Use the project's prescribed figure style and resolution. If no project-specific style exists, use readable axes, units, legends and a clean background. For segmentation, show the registered metrics (for example loss, mIoU and mDice) without assuming every project uses the same colors or metrics. Use 300 DPI for publication-quality PNG when required by the project.

## Checkpoint retention

Keep the current best checkpoint and same-run recovery checkpoint only as required. The final checkpoint must include all parameters needed for inference or document its external dependencies, versions, paths and hashes. If no valid validation result exists, report that no best checkpoint was selected; do not substitute the final epoch.
