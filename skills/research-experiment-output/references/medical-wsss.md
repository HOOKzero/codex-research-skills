# Medical-WSSS project-specific requirements

Apply this reference only inside the Medical-WSSS project. First read:
`docs/management/Training_Initialization_and_Seed_Policy.md`

The current project policy and experiment preregistration take precedence over defaults in this reference.

## Initialization and seed handling

- Follow the experiment-specific initialization strategy: independent method, controlled ablation, additive module, major architecture change, or same-run resume.
- Do not apply a blanket rule that every experiment must start from official pretrained weights. Controlled ablations may require a shared approved checkpoint; new modules may require independent initialization while compatible old parameters are reused.
- Use Seed 42 only when it is the current project default and the experiment registration does not specify a different seed list.
- Multi-seed experiments must execute and report the registered seeds. Do not replace a multi-seed protocol with a single seed.
- Record random seeds, random streams, worker/generator settings, initialization hashes, data order and augmentation settings as required by the current project policy.

## Checkpoint provenance

- Same-run resume is allowed only after verifying run identity, source, configuration, data split, progress continuity and logs.
- Do not overwrite source or frozen checkpoints.
- Historical branches, previous seeds, optimized prototypes or teacher artifacts may be reused only when the current project policy and the experiment's registered design explicitly permit the exact reuse.
- A fixed-support-set, patient-external D4 teacher or other special artifact must follow its current project-specific registration; do not infer permission from an old experiment.

## Patient-level evaluation and reporting

- Preserve patient-level split and aggregation rules.
- Record the exact dataset version, patient split, support/query definition and inference protocol.
- Distinguish exploratory support-set results from independent confirmation results.
- Do not claim independent confirmation unless the confirmation set and evaluation were actually independent under the project policy.

## Project-specific artifacts

Follow the current project management standard for naming, manifests, logs, curves, checkpoints and reports. If the project standard changes, update this reference only after checking the new policy and its effective date. Do not retroactively apply a new policy to historical runs.
