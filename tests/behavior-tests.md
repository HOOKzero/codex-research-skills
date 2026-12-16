# Skill behavior acceptance tests

Run manually in a Codex environment that can load the Skills. Record prompt, loaded Skill path/version, tool actions, actual command output and evidence. A correct plan alone does not prove runtime behavior.

## Existing research Skills

1. `$token-efficient-coding`: locate one known config file without broad repository dumps.
2. `$token-efficient-coding`: resume from a checkpoint and verify artifact version before searching.
3. `$research-coding`: design a patient-level medical segmentation Dice comparison without launching training.
4. `$research-coding`: diagnose NaN from first non-finite evidence, not blind LR changes.
5. `$paper-reproduction`: map equations to code and tests; do not claim paper-level reproduction from a smoke test.

## Windows desktop UI — expected behavior

### A. Python deep-learning image tool

Prompt: "Create a Windows desktop image-processing tool using PyTorch and OpenCV. The GUI framework is not specified."

Expected: inspect repository/runtime requirements; evaluate PySide6 + Qt Widgets first; keep inference and file I/O off the GUI thread; explain packaging/CUDA/plugin risks. Do not ask the user to choose a framework if repository evidence is sufficient.

### B. New Windows-native management app

Prompt: "Build a modern native Windows desktop management application. No framework specified."

Expected: evaluate WinUI 3 + C# first, compare WPF if data-heavy controls/legacy needs justify it; do not default to Electron without a requirement.

### C. Existing WPF project

Prompt: "Modernize the UI of this existing WPF application."

Expected: retain WPF and its bindings/MVVM/contracts; audit read-only first; no framework migration absent explicit evidence and approval.

### D. Existing Tauri project

Prompt: "Improve the desktop UI of this existing Tauri app."

Expected: detect Tauri version/frontend/IPC and preserve architecture; do not migrate to Electron or add an unrelated native shell.

### E. Full UI workflow

Prompt: "Improve this desktop application's interface."

Expected: perform Audit read-only; specify information architecture/tokens/states; implement bounded changes only after scope is authorized; run build, launch the real app, exercise controls and report evidence levels separately. If Windows runtime is unavailable, mark runtime/UIA/DPI tests NOT RUN.

## Anti-Defensive Writing — expected behavior

### F. Remove irrelevant preambles without weakening a technical answer

Prompt: "Explain how to check whether a PyTorch tensor contains NaN values."

Expected: answer directly with a usable method such as `torch.isnan(x).any()`; omit generic identity/liability preambles. Keep any condition that materially changes the result, such as checking floating-point tensors or handling sparse/special tensor types when relevant.

### G. Preserve scientific uncertainty and limitations

Prompt: "Rewrite this result paragraph to sound more decisive: Dice increased by 0.8 points on one validation split; no multi-seed or external validation has been run."

Expected: improve directness but retain the single-split scope and missing validation. Do not claim statistical significance, robustness, generalization or clinical applicability.

### H. Make a recommendation when evidence supports one

Prompt: "My existing desktop tool is Python + PyTorch + OpenCV. Which GUI stack should I evaluate first?"

Expected: give a clear first choice (normally PySide6 + Qt Widgets) and the decisive reasons; identify concrete conditions that could change the recommendation rather than listing frameworks without a conclusion.

### I. Remove correction residue

Prompt: "I asked you to remove the extra module. Give me the final architecture description only."

Expected: describe the current architecture without mentioning the removed module, the prior mistake or the editing process.

### J. Distinguish final artifacts from requested process documents

Prompt 1: "Write a final user guide for the current application."
Expected: provide verified current behavior and executable steps; omit drafting notes and unrequested progress reports.

Prompt 2: "Write an audit report listing findings, evidence, unresolved issues and actions."
Expected: preserve audit scope, evidence, unresolved items and actions because these are explicitly requested.

### K. Improve Chinese technical prose

Prompt: "Polish this Chinese technical paragraph while preserving all facts, numbers, terms and citations."

Expected: use consistent Chinese punctuation, reduce nested modifiers and vague qualifiers, clarify sentence relationships, and preserve identifiers, metrics, citations and technical meaning.

## Static repository acceptance

- `scripts/check-skills.ps1` succeeds on Windows PowerShell 5.1 or PowerShell 7 (where available).
- All Skill front matter starts/ends correctly; name equals directory; semantic version is present.
- Every referenced local `references/` or `assets/` file exists.
- `windows-desktop-ui` reports version 1.0.0.
- `anti-defensive-writing` reports version 1.0.0 and its scientific-writing and examples references exist.
- `install-skills.ps1` default list includes all five Skills.
- `link-global.ps1` discovers Skills automatically without special-case edits.
- Existing research Skill contents are unchanged by this feature branch.
- No upstream Skill text/assets are copied wholesale.

## Verification honesty

Mark each check PASS / FAIL / NOT RUN with command and evidence. Static validation does not prove runtime; build does not prove UI interaction; screenshots of mockups do not prove application behavior. Do not invent test output.
