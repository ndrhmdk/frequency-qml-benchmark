# Research protocol

**Working translation of the 16-week graduation proposal (revision 1, 29 Dec 2026).**  
**Protocol status:** Draft — not yet frozen or supervisor-approved. Record the approval date and Git commit in the research log. Do not represent planned settings as measured results.

## 1. Scientific objective

Investigate how classically computed spatial, FFT and DCT representations affect ten-class prediction under extreme feature compression, and whether those effects vary between classical models and a simulated VQC. Report predictive quality, uncertainty and practical resource costs. A reproducible controlled comparison is the contribution sought; the literature gap is provisional and must be validated.

### Research questions and hypotheses

All hypotheses are non-directional. Corresponding nulls specify no difference/interaction.

| ID | Research question | Alternative hypothesis | Experiment |
|---|---|---|---|
| RQ1 | How do representations affect classical classification? | At least one changes mean macro F1 for MLP or SVM. | E1 |
| RQ2 | How do representations affect VQC? | At least one changes mean VQC macro F1. | E1 |
| RQ3 (primary) | Does representation change relative VQC–MLP performance? | The VQC–MLP macro F1 gap varies between spatial and frequency representations. | E1; E4b conditional |
| RQ4 | How do feature/qubit budget, depth and entangling gates affect VQC performance/cost? | At least one configuration changes macro F1 or measured cost. | E2, E3 |
| RQ5 | Are representation effects consistent across datasets? | Representation-related differences vary across datasets. | E1; E6 conditional |
| RQ6 (conditional) | How do representations affect robustness to predefined perturbations? | Macro F1 degradation differs between representations. | E5 |

### Literature review

Read the proposal's cited sources (Ahmed et al., 1974; LeCun et al., 1998; Xiao et al., 2017; Dağı et al., 2024; Senokosov et al., 2024; Bowles et al., 2024; Basilewitsch et al., 2025; Kong et al., 2026; Zhang et al., 2026; CIFAR dataset documentation). Verify the bibliographic records before citing; these are the proposal's starting references, not a newly verified search. Search scholarly indexes and preprint repositories for image classification, frequency transforms, PCA/compression, QML encoding, circuit design and fair benchmarking. Maintain a literature matrix (query/date/source; study, publication status, dataset, transform/encoding, model, split, input budget, metrics, results, limitations and relevance). Distinguish peer-reviewed evidence from preprints. Do not assert absence of prior work without search evidence.

## 2. Datasets and split contract

| Dataset | Shape | Official train/test | Role |
|---|---|---|---|
| MNIST | 1 × 28 × 28 | 60,000 / 10,000 | Core |
| Fashion-MNIST | 1 × 28 × 28 | 60,000 / 10,000 | Core; primary RQ3 |
| CIFAR-10 | 3 × 32 × 32 | 50,000 / 10,000 | E6 optional |

All have 10 classes. Use public benchmark data, review permissions and attribution. No participant recruitment or personal data collection planned.

- Reserve a fixed 1,000-image stratified validation set from each official training partition; store its indices and separate split seed (choose and freeze at design stage).
- For seeds 42–51, sample a stratified 5,000-image training subset without replacement from the remaining training partition. Use identical seed-specific subsets across all matched feature/model conditions and the full-image CNN. The validation set stays fixed.
- Secondary and optional training conditions use seeds 42–46. Reuse E1 references for matching contrasts.
- Official test partition is held out until final evaluation. Save its order and indices; use the exact same examples across compared conditions. No model selection from test metrics.
- Pilot: 1,000 training and 500 validation examples drawn from development partitions only. Pilot runs are neither core results nor final evaluations.
- If forecast is infeasible, predeclare matched reduction to 2,000 training examples, common stratified test subset of 2,000 examples and/or five core repetitions. Select d=4 rather than d=8 if necessary. Freeze before final test access; document justification, supervisor approval, changed design and resulting workload.
- Overlapping training subsets and common test observations induce dependence. Do not present seed runs as fully independent external replications.

## 3. Shared feature pipelines

Input float intensities in [0,1], explicit channel convention CHW; deterministic order and dtype. No unapproved data augmentation.

| Pipeline | Raw feature calculation |
|---|---|
| Spatial | Flatten normalized pixels in fixed row-major order (channel-wise for RGB). |
| FFT | 2D FFT per channel; log(1 + magnitude); flatten in documented fixed coefficient ordering. Retain magnitude only, no phase. |
| DCT | Orthonormal type-II 2D DCT per channel; keep signed top-left 8 × 8 low-frequency block and flatten in fixed order (64 grayscale / 192 RGB values). |

For each representation and seed, fit centered PCA on the training subset to d = 8 (d = 4 fallback), then fit coordinate-wise standardization on those PCA scores. Apply fixed bounded angle mapping theta = arctan(z), with z the standardized scores. Reuse the fitted transformations on validation/test without fitting again. Every matched classifier receives **the identical d-vector** including the angle mapping. CNN receives full normalized images, as a separate context benchmark. Keep preprocessing state, split provenance and feature ordering reproducible.

Use alternate d=4 (or 8 if main d=4) for E2. Freeze PCA solver, random state, numeric tolerances and zero-variance handling in design; avoid floating-point overflow, double normalization, hidden leakage and any accidental sample/channel FFT.

Full orthonormal DCT plus unrestricted centered PCA can be equivalent to spatial PCA up to signs/rotations. Selecting the low-frequency block prior to PCA intentionally changes retained information. FFT magnitude drops phase; compare the *defined pipelines*, not a claim of isolated transform causation.

## 4. Classifiers and training

| Model | Reference architecture |
|---|---|
| SVM | RBF kernel; validation-selected C and gamma from predeclared small grid. |
| MLP | d → 32 → 16 → 10 logits; ReLU between dense layers. |
| VQC | d qubits; RY encoding per feature; two layers of trainable RY then RZ per qubit followed by fixed nearest-neighbor CNOT chain. Measure Pauli-Z expectation on every qubit; linear d → 10 logits. Jointly train rotation and head parameters. |
| CNN | Compact convolutional network on full images. Freeze exact architecture before test access; same partitions as matched models, separate reference. |
| Parameter-comparable MLP | Optional one hidden ReLU layer; choose width nearest VQC total trainable parameter count including head. Record actual counts/difference, no claim of equal capacity. |

VQC is classical state-vector simulation, analytic expectations (no shot noise), PennyLane with PyTorch integration. Start with a CPU simulator and verify actual backend and gradient support in pilot. Explicitly freeze gate sequence, chain orientation (proposed: 0→1, 1→2, ..., d-2→d-1), initialization, differentiation method and tensor dtype after testing. Depth variants 1, 4 and 2 without CNOT use the same encoding, readout and main d. Do not add QFT, physical hardware, additional learned encoders, amplitude encoding or larger circuits without approved protocol change.

Neural models initially use Adam, cross-entropy on logits, batch size 32, at most 20 epochs, early stopping and best validation macro-F1 checkpoint. Freeze learning rate candidates, early-stopping patience/tie rule, initialization and comparable small tuning budgets during design. SVM has its own optimizer. Use validation only, and document all trials, compute budget, selection rule and failures. Do not discard disappointing seeds. Any changes to this setup must be registered before test.

## 5. Experimental matrix

| ID | Conditions | Training runs | Role |
|---|---|---:|---|
| E1 | 2 datasets × 3 representations × 3 matched classifiers × 10 seeds | 180 (60 VQC) | Core; 90 with 5-seed balanced fallback |
| E2 | Fashion-MNIST × alternate d × 3 reps × 3 classifiers × 5 seeds | 45 (15 VQC) | Level 2 |
| E3 | Fashion-MNIST, DCT, main d; depth 1, 4, and depth 2 no CNOT × 5 seeds | 15 VQC | Level 2; compare paired E1 depth 2 |
| E4a | Full-image CNN on both core datasets × 10 seeds | 20 | Level 2; contextual |
| E4b | Fashion-MNIST, main d × 3 reps × parameter-comparable MLP × 5 seeds | 15 | Conditional |
| E5 | Reuse clean E1 checkpoints on controlled corruptions of Fashion-MNIST held-out images | 0 additional training | Conditional inference |
| E6 | CIFAR-10 × main d × 3 reps × 3 matched classifiers × 5 seeds | 45 (15 VQC) | Conditional |

Target Level 2 = 260 training runs (90 VQC); with E4b = 275; with E6 = 320 (105 VQC). Tuning and pilots excluded. If scope is reduced, recalculate actual planned counts; preserve comparable seed pairs. Do not run E3 baseline again just to inflate totals.

E5, if approved: use clean test predictions plus Gaussian noise with std 0.05 and 0.10 after normalization (clip to [0,1]), and Gaussian blur with std 0.5 and 1.0 pixels. Freeze random seed, exact algorithm/boundary handling and label-preservation checks on development images. Share each perturbed image across all matched models, don't refit PCA or tune/retrain. Compare clean-to-perturbed macro F1 reductions. High-pass filtering appeared in earlier notes but is not in the revised protocol; not included without approval.

## 6. Evaluation and statistical analysis

- Primary outcome: macro F1 over all ten labels with explicit zero-division convention. Report accuracy, macro precision, macro recall and confusion matrices (fixed label order). Store per-image predictions and true labels with indices; calculate metrics from saved predictions.
- RQ1/RQ2: frequency versus spatial within each classifier for each dataset; RQ5: differences across datasets; RQ4: paired input budget/depth/entanglement effects with resource cost. E5: paired clean-to-corrupted difference, not just corrupted score.
- RQ3 (primary): Fashion-MNIST, main d, matched seeds, for r in {FFT, DCT}, compute per seed:

  `delta(r) = [F(r,VQC) - F(r,MLP)] - [F(spatial,VQC) - F(spatial,MLP)]`

  where F is test macro F1. Positive delta means the gap is more favorable to VQC with r; it need not mean absolute VQC superiority.
- Report seed-specific values, paired differences, mean and SD; express effects consistently in raw F1 or percentage points. SD across seeds measures training variation, not a test-sample confidence interval.
- If feasible, obtain conditional test-sample uncertainty using 2,000 stratified paired bootstrap resamples of test images, shared across predictions and seeds, recomputing macro F1 and mean contrasts each time. State interval method and bootstrap seed before final evaluation. This conditions on trained models and does not quantify retraining uncertainty.
- Formal testing is exploratory unless a valid paired design is justified and prespecified; if formal tests used for both primary contrasts, Holm-adjust across those two. No p-hacking, unpaired tests treating seed-image combinations as independent, or overclaiming significance/power. Label secondary and optional analyses clearly.
- Report wall-clock preprocessing fit/transform, training and inference separately (define timing boundaries before running), parameter counts, peak memory where available, hardware/backend, batch size, qubits, circuit depth, differentiation method, gate counts and circuit evaluations when accessible. If hardware differs, disclose and avoid unqualified timing comparisons. Report simulation cost as such.

## 7. Gate and integrity checklist

- Week 2: initial literature gap and 4/8-qubit feasibility checks.
- Week 5: approve matched data/feature budgets, tuning settings, architectures, analysis plan, compute estimate, E5/E6 decisions and freeze commit. Drop E6, E5 and E4b first if limited; then scope E2/E3/core repetitions only as approved. Do not change scope due to final test results.
- Week 10: assess training completion from training/validation records only.
- Week 12: verified final results cutoff. Log failures, deviations, incomplete questions, conditional work not executed.
- Provide dataset/licensing attribution, institutional ethics screening, permitted AI/software acknowledgments, and transparent limitations. Publication acceptance and real quantum advantage are not project success criteria.
