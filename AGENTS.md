# AGENTS.md — research coding instructions

## Project and purpose

This repository supports a 16-week graduation research project:

**Frequency-Domain Feature Representation for Classical and Hybrid Quantum-Classical Image Classification: A Controlled Comparative Study**

Build a reproducible Python benchmarking framework, not a commercial application. Investigate whether spatial, FFT and DCT feature representations change the relative performance of classical and simulated hybrid quantum-classical classifiers under matched input and data budgets. The research must be valid even if the quantum model performs worse.

The committed target is Level 2 (subject to supervisor approval and feasibility). Level 3 is optional. Do not make graduation depend on optional extensions.

## Read before changing code

- [README.md](README.md): project overview, workflow and scope.
- [docs/RESEARCH_PROTOCOL.md](docs/RESEARCH_PROTOCOL.md): detailed experimental protocol and research questions.
- [docs/IMPLEMENTATION_PLAN.md](docs/IMPLEMENTATION_PLAN.md): architecture, interfaces, weekly work and acceptance criteria.
- [docs/RESEARCH_LOG.md](docs/RESEARCH_LOG.md): current project state, decision log, pending approvals and session handoff.

The reference is the updated 16-week Final Graduation Research Proposal (revision 1, 29 Dec 2026). These Markdown documents translate it into implementation guidance; they are not evidence of completed implementation or formal protocol approval. If the user, approved protocol and implementation disagree, identify the conflict and obtain clarification before changing scientific assumptions. Update the log and protocol version for approved changes.

## Research priorities

1. First build and test the shared data partitions, feature pipelines and classical baselines.
2. Build the small differentiable state-vector VQC; validate shapes, gradients and runtime before scaling.
3. Complete balanced E1 (target 180 training runs; approved fallback 90). Level 2 also targets E2 (45), E3 (15), E4a (20): total 260 runs.
4. Only after feasibility review: E4b adds 15 runs (total 275); E5 is inference-only robustness; E6 adds 45 CIFAR-10 runs (maximum planned total 320). Do not start optional experiments without approval.
5. Produce verifiable predictions, metrics, cost records, figures, analysis scripts and thesis evidence. Avoid optimizing for a favorable finding.

## Non-negotiable scientific rules

- Use one fixed stratified validation set per dataset; use shared seed-specific training indices and the same held-out test indices across matched methods. Use seeds 42–51 (42–46 for reduced/secondary runs). Save indices.
- Fit PCA and scaling ONLY on the relevant training subset; use the fitted objects for validation/test. Apply identical arctan-mapped features to matched SVM, MLP and VQC. Never use final test data to fit, tune, select, stop, alter features, or choose experiments.
- Frequency features are computed classically. FFT magnitude discards phase; DCT is a signed, selected low-frequency block before PCA. Do not silently switch to full DCT, QFT, amplitude encoding, or a different transform.
- Main task is ten-class classification (MNIST and Fashion-MNIST); choose d=8 or fallback d=4 by approved profiling. Feature d equals qubit count. Fixed reference VQC: RY input, two trainable RY/RZ layers with nearest-neighbor CNOT chain per layer, Pauli-Z expectations and linear 10-logit head.
- CNN consumes full images and is a contextual reference, not an input-matched competitor. Parameter matching does not establish equal expressive capacity.
- Use validation macro F1 for model selection; primary evaluation outcome is test macro F1. RQ3 primary contrasts are representation-by-classifier differences on Fashion-MNIST (FFT/DCT versus spatial; VQC versus MLP), not maximum accuracy.
- Keep paired seeds and shared test observations explicit. Never treat images × seeds as independent replicates or claim real-hardware quantum speedup/quantum advantage from simulation.
- Report failures, incomplete runs, negative results, deviations, and actual versus planned workload. Do not fabricate metrics, citations, completion status, checkpoints or results.
- No final-test execution before protocol freeze and explicit user/supervisor approval. Never use test outcomes to decide fallback, scope or tuning. Do not launch full runs or paid compute without user authorization.

## Engineering workflow

- Inspect the existing repository before editing. Preserve working code and its conventions. Use modular, typed Python where practical; small functions, explicit tensor shapes, consistent naming, clear docstrings for research-relevant behavior.
- Prefer Python, NumPy, SciPy, scikit-learn, PyTorch/torchvision, PennyLane, pandas, Matplotlib/seaborn, pytest. Pin compatible versions after environment validation; don't invent verified package compatibility.
- Keep experiments configuration-driven. Notebooks are for exploration/visualization, never the only implementation. No unnecessary web UI, databases, cloud infrastructure, or unrelated quantum networking.
- Work in small increments: describe intent, edit the smallest relevant module, run focused tests, then broader regression tests. Run only smoke/pilot jobs by default. Expose dry-run and resume behavior before long experiment execution.
- Do not overwrite prior run artifacts. Record resolved config, code revision, seeds, data provenance, preprocessor/checkpoint, label ordering, predictions, metrics, resource measurements and run status. Capture environment and package versions. Store raw datasets and heavy artifacts outside Git; do not commit secrets.
- Use reproducible CLI entry points; if a proposed command doesn't exist yet, label it as such. Validate real commands and tests before marking complete.
- When a user requests a new feature, link it to a research question or deliverable. Flag scope creep, scientific deviations, and compute cost. Prefer simple explanations suitable for a student learning QML.
- At the end of substantial work, update RESEARCH_LOG.md with what was actually changed, exact verification commands/results, blockers, decision IDs and the next achievable task. Do not mark a milestone done without evidence.

## First task if the repo is empty

Read the documents, inventory environment/hardware and existing files, initialize the minimal package/config/tests structure, and implement the split generator and feature preprocessing with synthetic tests. Prepare a pilot plan. No full dataset download, large training sweep or final held-out evaluation without approval.
