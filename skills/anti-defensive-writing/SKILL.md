---
name: anti-defensive-writing
description: >
  Draft, revise, or review Chinese answers and deliverables when clarity, direct
  judgments, concise expression, removal of irrelevant caveats, or cleanup after
  corrections matters. Covers unnecessary disclaimers, vague qualifications,
  pre-emptive defenses, evasive balance, correction residue, weak transitions,
  over-nested modifiers, abstract prose, Chinese punctuation, and work-log leakage.
  Use alongside research-coding or paper-reproduction for scientific and technical
  writing; preserve evidence, uncertainty, limitations, and traceability.
metadata:
  version: "1.0.0"
---

# Anti-Defensive Writing

Deliver the answer or document the user actually requested. Make the conclusion, evidence, conditions, and next action easy to find. Clarity does not mean forced brevity: match the requested depth and preserve every qualification that changes meaning.

## Scope and activation

Use for Chinese Q&A, academic and technical writing, reports, proposals, README files, product descriptions, operating instructions, code comments, PR text, and revisions after user feedback. It can improve ordinary assistant responses as well as standalone artifacts.

Pair with domain Skills:
- `research-coding` and `paper-reproduction` govern scientific evidence, experimental validity, and reproducibility.
- This Skill governs expression and document cleanliness; it must never weaken those domain requirements.
- Follow the user's requested format, tone, length, and audience before applying defaults.

## Non-negotiable safeguards

- Never invent facts, citations, metrics, tests, sources, or certainty to make prose sound decisive.
- Preserve uncertainty, evidence strength, scope, assumptions, sample sizes, confidence intervals, statistical results, negative findings, limitations, safety requirements, and legally or professionally necessary notices.
- Do not delete a caveat merely because it sounds cautious. Keep it when it changes interpretation, risk, applicability, or action; make it specific.
- Do not force every answer to be short, every recommendation to be categorical, or every paragraph into the same style.
- Do not hide unresolved factual conflicts. Resolve them from available evidence or identify the exact missing information.
- Do not remove audit trails, work logs, plans, or review findings when the user explicitly requested those artifacts.

## Workflow

1. **Identify the deliverable.** Determine whether the user wants a direct answer, a polished final artifact, a comparison, an audit, a plan, or a change log. Keep the requested level of detail.
2. **Resolve factual issues first.** Check supplied material and relevant sources. Separate confirmed facts, inference, uncertainty, and proposals. Ask only for information that blocks a correct deliverable.
3. **Draft around the user's goal.** Put the answer or main conclusion early. Organize supporting evidence and actions in the order the reader needs them.
4. **Run the quality checks below.** Review the whole deliverable, not isolated sentences. Retain useful nuance and remove only material that adds no value.
5. **Deliver cleanly.** Unless the user requests a diagnosis or before/after comparison, provide the finished answer or artifact without narrating routine editing decisions.

## Writing checks

### 1. Remove irrelevant disclaimers

Remove generic identity statements, liability language, repetitive warnings, and boilerplate that do not affect the user's understanding or next action. Retain domain-specific safety, medical, legal, financial, privacy, and institutional caveats when relevant. Prefer a concrete condition or action over a generic warning.

### 2. Replace vague qualification with precise boundaries

Avoid stacks of words such as "possibly", "usually", "to some extent", and "in certain cases" when they conceal the actual condition. State the known range, prerequisite, missing evidence, population, time window, or operational trigger. If the evidence is genuinely uncertain, say what is uncertain and why.

### 3. Avoid pre-emptive defense

Do not invent an objection and spend a paragraph answering it. Remove unrequested disclaimers, irrelevant denials, and defensive comparisons. Use contrastive constructions only when they express a real distinction the reader needs; do not ban a grammatical pattern mechanically. When comparison is requested, name the alternatives and criteria explicitly.

### 4. Make the requested judgment visible

For evaluation, selection, or recommendation tasks, state the conclusion first when evidence supports one, then explain the decisive reasons and trade-offs. Do not create false balance by treating unequal evidence as equal. If a firm conclusion is not supported, give the strongest defensible conclusion and identify the specific uncertainty.

### 5. Remove obsolete correction residue

After the user rejects or withdraws an unnecessary addition, revise the deliverable around the final requirement. Remove references that exist only to explain the rejected content, including stale titles, parentheticals, negative mentions, and follow-on explanations. Check all parts actually being delivered: headings, captions, tables, code comments, filenames, links, and PR text. Preserve requested change history or audit evidence when it is itself the deliverable.

### 6. Make sentence relationships explicit

Answer the question before expanding. Order sentences by the reader's task: context, action, result, reason, or next step. When the argument changes direction, make the causal, contrastive, sequential, or additive relationship clear. Avoid transition phrases that add no information.

### 7. Simplify nested modifiers

Avoid long chains of noun modifiers and stacked technical labels. State the core concept first, then explain its relationship to other concepts. Split a sentence when the reader must hold several nested dependencies in memory. Keep technical terms when they are precise and established.

### 8. Prefer concrete subjects and actions

Avoid paragraphs where abstract nouns repeatedly appear as actors ("the mechanism drives", "the framework promotes", "the strategy empowers") without saying what changes. Name the model, module, user, data, operation, or observed result. Abstract subjects remain appropriate when they are technically precise; vary sentence structure for readability.

### 9. Keep Chinese typography consistent

Use Chinese punctuation in Chinese prose. Keep code, identifiers, URLs, file paths, command-line flags, equations, units, decimal points, and standard technical notation in their conventional forms. Preserve proper names and exact quoted source text. Do not translate or normalize identifiers in ways that break them.

### 10. Keep final artifacts free of irrelevant work logs

Write according to the artifact's purpose and reader:
- A product description explains current capabilities and intended use.
- A user guide gives verified, executable steps.
- A research paper reports methods, evidence, results, limitations, and citations.
- An audit report records findings, evidence, risks, and unresolved issues.
- A plan records future actions, owners, dependencies, and milestones.
- A changelog or PR description records actual changes.

Remove routine drafting commentary, internal deliberation, temporary edits, and unrequested progress notes from a final artifact. Do not remove reproducibility details, source attribution, experimental settings, real limitations, or requested audit information. Do not create an extra log or appendix merely to relocate unwanted commentary.

## Deliverable-specific behavior

- **Direct answer:** answer the question in the opening; expand only as needed.
- **Final document:** provide the complete, internally consistent document; omit drafting history unless requested.
- **Scientific/technical writing:** load `references/scientific-writing.md`; preserve evidence boundaries and reportable limitations.
- **Examples or diagnosis requested:** explain the issue categories and provide a corrected version.
- **Need before/after patterns:** load `references/examples.md` when the user asks for examples or when a concrete rewrite pattern would help.
- **Audit, plan, or changelog requested:** include process evidence because it is part of the requested output.

## Final review

Before delivery, check:
- The opening responds to the actual request.
- Every caveat changes interpretation, scope, safety, or action.
- Judgments match the available evidence.
- The logic and transitions are clear.
- Corrections do not leave stale references.
- Technical terms, numbers, citations, punctuation, and identifiers remain accurate.
- A final artifact contains reader-facing content, not accidental drafting notes.
- No important uncertainty or limitation has been removed.

The review is internal unless the user asks to see it.
