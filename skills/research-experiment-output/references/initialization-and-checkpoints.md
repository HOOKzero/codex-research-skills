# Initialization and checkpoint recording

This reference operationalizes the initialization rules in the main Skill. The project policy and experiment preregistration determine the actual strategy.

## Required manifest fields

Record at least:
- `experiment_id`, `run_id`, `random_seed`
- `initialization_strategy`
- `source_checkpoint_path`, `source_checkpoint_sha256`
- `source_checkpoint_run_id` or official pretrained source/version
- `loaded_parameter_groups`
- `skipped_parameter_groups`
- `newly_initialized_parameter_groups`
- `optimizer_reinitialized`
- `scheduler_reinitialized`
- `resume_from_same_run`
- `data_version`, `split_id`, `patient_grouping_policy`
- `code_commit`, environment and reproduction command

Use the project's existing schema where available; do not introduce duplicate or incompatible keys merely to match this list.

## Controlled ablations

For a fair training-strategy or loss ablation:
1. Select one approved common checkpoint.
2. Verify that all compared arms start from the same checkpoint hash.
3. Keep data split, preprocessing, training budget, optimizer policy and evaluation protocol controlled unless the ablation explicitly changes one of them.
4. Record the intended difference between arms.
5. Keep each arm's output directory and subsequent checkpoints separate.

## New modules and architecture changes

- Load only parameters whose tensor shape, meaning, and role are compatible.
- Initialize new parameters according to the method's declared initialization.
- Record partial-load keys, skipped keys, unexpected keys, and any shape adaptation.
- For a major architecture change, document why old task parameters are or are not reusable.

## Same-run resume

Before resuming, verify run identity and provenance. At minimum check the run manifest, checkpoint metadata, configuration, data split, epoch/step, optimizer/scheduler state when applicable, and hash. If identity cannot be established, do not label the action a same-run resume.

## Hashes and immutable source artifacts

Never modify the source checkpoint in place. Store derived artifacts separately and record hashes for inputs and final artifacts when required by project policy.
