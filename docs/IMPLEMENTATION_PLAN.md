# Implementation plan and architecture

This is a recommended engineering blueprint, not an existing codebase. Preserve useful existing code if present and adapt paths intentionally. Research settings in [RESEARCH_PROTOCOL.md](RESEARCH_PROTOCOL.md) take precedence over convenience.

## 1. Technology stack

- Python in an isolated environment; select and pin a compatible Python/package version combination during the pilot.
- NumPy/SciPy (image transforms), sklearn (PCA, scaling, SVM, metrics), PyTorch/torchvision (datasets and neural models), PennyLane (differentiable state-vector VQC).
- pandas, Matplotlib, seaborn (results/figures), pytest (tests), Git/GitHub (version control).
- YAML or JSON configs; choose a single validated config loader. Jupyter optional for exploration only.
- CPU-first simulation pilot; use existing workstation/university resources. Record machine, memory, OS, versions, device and backend. The proposal suggests 16 GB RAM as a starting point, not a guarantee. Cloud spending requires explicit approval (proposal's provisional cap US$50, not a quotation).

## 2. Proposed repository layout

```text
frequency-qml-benchmark/
├── AGENTS.md
├── README.md
├── docs/
│   ├── RESEARCH_PROTOCOL.md
│   ├── IMPLEMENTATION_PLAN.md
│   ├── RESEARCH_LOG.md
│   └── literature_matrix.csv            # create in Phase 1
├── pyproject.toml                       # packaging, test config, dependencies
├── requirements-lock.txt                # verified/pinned environment
├── .gitignore
├── configs/
│   ├── pilot.yaml
│   ├── e1_core.yaml
│   ├── e2_dimension.yaml
│   ├── e3_ablation.yaml
│   ├── e4a_cnn.yaml
│   ├── e4b_capacity.yaml               # conditional
│   ├── e5_robustness.yaml              # conditional
│   └── e6_cifar10.yaml                 # conditional
├── src/frequency_qml/
│   ├── __init__.py
│   ├── cli.py                          # explicit commands
│   ├── config.py                       # validate and resolve configuration
│   ├── data/
│   │   ├── datasets.py
│   │   ├── splits.py
│   │   └── perturbations.py
│   ├── features/
│   │   ├── spatial.py
│   │   ├── fft.py
│   │   ├── dct.py
│   │   └── preprocessing.py
│   ├── models/
│   │   ├── svm.py
│   │   ├── mlp.py
│   │   ├── cnn.py
│   │   └── vqc.py
│   ├── training/
│   │   ├── trainers.py
│   │   ├── search.py
│   │   └── timing.py
│   ├── evaluation/
│   │   ├── metrics.py
│   │   ├── contrasts.py
│   │   ├── bootstrap.py
│   │   └── plots.py
│   └── experiments/
│       ├── manifest.py
│       ├── runner.py
│       └── artifacts.py
├── tests/
├── notebooks/                           # exploratory only
├── data/                                # ignored raw data
├── artifacts/                           # ignored bulky artifacts
├── results/                             # curated, shareable summaries
└── figures/                             # curated, reproducible plots
```

Keep modules small; use a single configurable experiment runner, not one copied training script per condition. Avoid extra frameworks and infrastructure until needed. Files shown as future work are not implemented by this documentation pack.

## 3. Module contracts

| Component | Input → output / responsibility |
|---|---|
| Dataset loader | Dataset identifier, root, partition → normalized float CHW image, integer label (0–9), stable image index; explicit download permission. |
| Split manager | Official-label array, split settings → persisted stratified indices, metadata, split hash. Training & validation disjoint; same test indices across matched conditions. Do not open test images until authorized. |
| Raw feature module | batch N×C×H×W → N×K spatial/FFT/DCT feature matrix; no fitting. |
| Fitted preprocessor | train features only → PCA + scaling state; transform returns N×d arctan features. Fit same state once per dataset/representation/seed/d; share across matched models. |
| Classifier | N×d input (MLP/VQC) → N×10 logits; SVM supports labels via fit/predict; CNN N×C×H×W → N×10 logits. |
| Trainer | resolved config, train/val data → best validation checkpoint, history, status, selected parameters and timers; no final-test argument. |
| Runner | generate unique run manifest, execute authorized conditions, capture artifacts, leave a clear failure record, safely resume/skip completed identical runs. |
| Evaluator | locked manifest/approved checkpoint and authorized held-out data → indexed predictions, metrics, confusion matrix, timing. |
| Analyzer | verified predictions + metadata → paired contrasts, uncertainty, tables, figures. Reject incompatible splits, missing pairs and duplicate runs; explicitly report partial coverage. |

Where possible store a stable pipeline key tied to dataset version/split hash, representation, d, transform config and code version. Cache precomputed raw features if useful; never reuse fitted state across different training subsets. Test no accidental refitting when inference loads saved state.

## 4. Config specification and run identity

Implement a validated schema before generating sweeps. Example *proposed* single pilot config (not executable yet):

```yaml
protocol_version: draft-0
experiment: pilot
stage: development
dataset: fashion_mnist
seed: 42
split:
  validation_size: 1000
  training_size: 1000
  pilot_validation_size: 500
  validation_split_seed: null # must be specified and recorded in pilot
features:
  representation: dct
  dimension: 4
  dct_block: [8, 8]
  angle_mapping: arctan
model:
  name: vqc
  depth: 2
  entanglement: true
  backend: default.qubit # proposed; validate actual installed backend
  shots: null # analytic expectation
training:
  batch_size: 32
  max_epochs: 20
  optimizer: adam
  learning_rate: null # explicitly choose in pilot
  patience: null # explicitly choose in pilot
evaluation:
  primary_metric: macro_f1
  allow_held_out_test: false
```

Resolve every null/placeholder explicitly where required; analytic shots=null is intentional. The split pilot must be drawn from the corresponding development partitions, not redefine the held-out test. Use approved split manifest as single source of truth. Store seed lists and grids for each experiment separately. Validate model–representation compatibility (CNN requires full image); dimension ≤ rank, d = VQC qubits; reject unsupported experiment IDs or test access inconsistent with phase/approval. Record frozen config and Git revision.

Run ID should distinguish experiment, data/split, representation, model, dimension, circuit variant, seed, tuning/refit phase and resolved config digest. Do not silently overwrite or mix protocol versions. An exact planned condition missing or failed must appear in the manifest. Separate pilot, tuning, final training and held-out evaluation records.

### Proposed CLI (implement and verify; not current commands)

```bash
# After packaging and environment setup:
python -m frequency_qml.cli inspect
python -m frequency_qml.cli plan --config configs/pilot.yaml
python -m frequency_qml.cli train --config configs/pilot.yaml
pytest -q
# After approval, explicit selected manifests:
python -m frequency_qml.cli plan --config configs/e1_core.yaml
python -m frequency_qml.cli train --config configs/e1_core.yaml --resume
# Only AFTER freeze and explicit held-out approval:
python -m frequency_qml.cli evaluate --manifest <approved-manifest> --split test
python -m frequency_qml.cli analyze --manifest <approved-manifest>
```

Plan/dry-run must list conditions/model counts, expected artifacts, missing required settings and estimated compute, without starting training. Prefer an explicit flag/approval record for any data downloads, test execution, full grid, paid compute or destructive operation.

## 5. Experiment storage

One directory per immutable run ID, for example:

```text
artifacts/runs/<run-id>/
├── config.resolved.yaml
├── provenance.json          # code commit, versions, hardware, source, seed, split hash
├── split_indices.npz        # or reference to immutable split artifact
├── preprocessor.joblib      # matched models; or reference to shared persisted artifact
├── checkpoint.pt           # neural model; SVM serialized separately
├── train_history.csv
├── validation_metrics.json
├── runtime.json
├── status.json              # planned/running/succeeded/failed/skipped, errors
├── predictions.test.csv     # only after approved final evaluation
└── metrics.test.json
```

Predictions minimally include dataset, test ID/index, true label, predicted label, run ID, split, condition/corruption where applicable. Optional logits/scores may differ by model and should be clearly identified. Store 10-class confusion matrix; measure metrics from predictions, not copied summaries. Resource records include timing scope/units, hardware/device, trainable counts or N/A for SVM, memory measurement method or N/A, circuit metadata for VQC, package version. Save logs for failures, not fabricated zeros.

Separate curated summary CSVs and figures from heavy files. A reproducibility README should explain how to regenerate them. Do not load untrusted serialized model files. Use .gitignore for venv, caches, raw data, logs, heavy artifacts, credentials and secrets; document how permitted artifacts are stored/shared.

## 6. Test plan

All routine tests should run with synthetic data without network, final test access or large training.

| Test group | Acceptance evidence |
|---|---|
| Splits | Expected cardinality/class balance, deterministic with same seed, train/val disjoint, valid indices, matched splits, explicit seed handling. |
| Features | Correct shape, finite values, known constant/impulse cases; DCT exactly signed 8×8 per channel; FFT magnitude and axis/order correct; RGB concatenation. |
| Leakage | Training-only PCA/scaler fit; changing val/test examples does not alter fitted parameters. Inference uses frozen state; all matched models share identical transformed values. |
| Models | SVM smoke fit/predict; MLP/CNN logits N×10; VQC expectation dimension d, logits N×10, valid gradients and parameter updates; depth/no-CNOT gate inspection; small subset overfit diagnostic. |
| Runner | Deterministic manifests count E1=180 and E2=45 etc.; unique IDs, no overwrite, safe resume, failed status; test guard rejects unapproved evaluations. |
| Metrics | Known-label fixture including absent classes; fixed 10 labels, manual macro F1 reference, confusion/accuracy consistency. |
| Statistics | Hand-calculated RQ3 contrast cases; missing pair rejection; paired bootstrap uses same sampled indices across conditions and seeds; deterministic bootstrap seed. |
| Integration | Tiny synthetic or development-only end-to-end path: split → preprocess → train → validate → persist/load → identical predictions within tolerance. Separate explicitly authorized final-test path. |

Quality gates: pytest results recorded; smoke run produces artifacts; no train/test leakage; actual observed runtime recorded before scheduling many jobs. Reproducibility may not be bitwise across hardware; state tolerance and deterministic settings.

## 7. Six institutional phases (16 weeks)

| Week | Tasks | Evidence / acceptance |
|---:|---|---|
| 1 | Confirm topic, ethics screening, literature matrix, start Git/env inventory | Supervisor direction; paper search log, hardware notes |
| 2 | Learn transforms, PCA, encoding/gates/measurement; tiny simulator pilots at d=4 and d=8 | Preliminary timing, gradient checks, provisional research gap |
| 3 | Requirements, module interfaces, split and artifact design | Architecture, data contract, config schema draft |
| 4 | Prototype transforms and model interfaces; test shapes and timing | Working development-only prototype and tests |
| 5 | Pilot 1k train/500 val; forecast runtime; fix tuning grids, splits, dimensions, settings and statistical plan | Approved scope, frozen protocol commit, planned manifest |
| 6 | Productionize dataset/splits/features, fitted pipeline and cache | Leak-free tested preprocessing |
| 7 | Implement SVM, MLP, CNN, shared trainers, validation selection | Validated classical baselines |
| 8 | Implement VQC, depth/entanglement variants, gradients, joint training | Working quantum model; backend profiling |
| 9 | Execute balanced main benchmark training/validation, monitor failures | E1 records; checkpoints; track actual vs plan |
| 10 | Finish E1 and prioritized E2/E3/E4a; decide readiness without test outcomes | Coverage report; all planned failures documented |
| 11 | Complete remaining approved training, audit and final-test evaluation only after freeze | Final predictions, integrity checks |
| 12 | Paired contrasts, uncertainty, costs, plots; E5/E6 if already approved and feasible | Finalized results cutoff; conditional analyses clearly labeled |
| 13 | Consolidate intro, literature, methods and implementation; draft results | Traceable thesis draft |
| 14 | Discussion, limitations, contribution, conclusion and reproduction appendix | Complete thesis draft for review |
| 15 | Supervisor feedback, citation verification, reproducibility audit, defense prep | Revised thesis and presentation |
| 16 | Submission, defense rehearsal, manuscript draft/roadmap if justified | Final graduation package |

Documentation, testing and writing occur throughout. Do not defer all experimental execution until Week 11. Early prototypes and pilot work in Phase 1–2 are allowed; full core training begins only after approved freeze.

### Feasibility decision

Measure actual per-run time for representative classical/VQC configurations, including validation, saving, and inference (development only). Extrapolate by config group rather than averaging all models; add tuning/failed-job and contingency allowance (proposed 20–30%, confirm). Record available machine-hours vs forecast. If the full target is infeasible, drop extensions first and request approved matched fallback; recalculate counts and runtime. Never pick scope based on held-out scores.

## 8. Deliverables / definition of done

Level 1 fallback: approved balanced E1 evaluation, transparent coverage/results, working reproducible framework, thesis and defense. Level 2 target: E1 + feature/qubit budget, depth/no-CNOT and CNN references. Level 3: additional capacity control, robustness and CIFAR-10 if approved. In every case:

- Code, install instructions and tests verified on a documented environment.
- Every conclusion traceable to archived configs, predictions and analysis output.
- Figures/tables include metric, dataset, comparison and uncertainty interpretation.
- Thesis explicitly states limitations, failures and uncompleted RQs; no speculative results.
- Check reproducibility by rerunning an approved representative development condition or verifying locked results from saved artifacts.
- Publication readiness also requires verified novelty, clear contribution, credible uncertainty, complete limitations and journal-specific requirements; never promise acceptance.
