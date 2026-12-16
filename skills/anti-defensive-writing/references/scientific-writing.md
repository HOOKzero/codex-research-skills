# Scientific and technical writing safeguards

Use this reference when editing papers, proposals, theses, experiment reports, method descriptions, result analysis, rebuttals, or research presentations. Concision must not come at the cost of scientific validity.

## Preserve the evidence boundary

Keep the distinction between:
- **Observed result:** directly measured or reported by the experiment.
- **Interpretation:** an explanation supported by the observed result and design.
- **Hypothesis:** a plausible mechanism that still needs testing.
- **Future work:** an uncompleted experiment or proposed extension.

Do not turn a hypothesis into a finding, correlation into causation, a trend into a significant effect, or an untested design rationale into an established mechanism.

## Keep reportable qualifications

Retain details that determine whether a result can be interpreted or reproduced:
- Dataset, cohort, sample size, inclusion criteria and split strategy.
- Patient-level versus image-level aggregation and any leakage controls.
- Metrics, units, confidence intervals, statistical tests, p-values and seed variation.
- Training protocol, initialization, preprocessing, checkpoints and evaluation conditions.
- External validation status, domain shift, class imbalance and known failure cases.
- Limitations that affect generalization, clinical use, or comparison with prior work.

Replace vague wording with exact information only when the source provides it. If a value or condition is absent, do not estimate it. Ask for the source or describe the gap outside the final artifact when it blocks publication-quality wording.

## Match claim strength to evidence

Examples of distinctions to preserve:
- "The method achieved a higher Dice score on this test split" is narrower than "the method is superior."
- "No statistically significant difference was detected" does not establish equivalence.
- "The ablation is consistent with the proposed role of the module" is not proof that the module is the sole cause.
- "Evaluated on four public datasets" does not establish broad clinical generalization.
- "The model produced a candidate mask" does not mean a clinician-validated segmentation.

Avoid unsupported terms such as "significantly", "robust", "generalizable", "state-of-the-art", "clinically applicable", and "first" unless the evidence and comparison protocol justify them.

## Improve style without changing science

- Put the main result or argument early, then state the evidence and interpretation.
- Prefer concrete subjects: "The boundary loss reduced..." when supported, rather than repeated vague claims about "the framework".
- Keep established method names, equations, symbols, abbreviations and citation links intact.
- Split long modifier chains, but do not replace precise technical terminology with imprecise everyday words.
- Retain limitations in the limitations section; do not recast them as internal work notes.
- Avoid repetitive "it should be noted", "it is worth mentioning", and generic hedging when the actual result can be stated directly.
- Keep necessary cautious language where study design, sample size, uncertainty or external validity requires it.

## Rebuttals and peer review

Respond to the reviewer’s actual point. State the change or evidence, identify the manuscript location, and explain the rationale. Do not add defensive claims unrelated to the comment. Do not claim a requested experiment was completed unless the data and logs support it. Distinguish a new analysis from a newly collected experiment.

## Final scientific integrity check

Before delivery, verify that shortening did not alter:
- Numerical values, units, signs, statistical significance, denominators or cohort descriptions.
- The meaning of comparisons, ablations, causal language or limitations.
- Citation placement, source attribution, equations or method definitions.
- The distinction between completed work and planned work.

If the source material cannot support a claim, remove the claim or ask for evidence; never repair the prose by inventing support.
