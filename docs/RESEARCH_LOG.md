# Research log and Codex handoff

Use this file as the project's living memory. Update after meaningful coding or research sessions, with actual evidence. This initial version reflects the updated proposal and attached 16-week project notes, not confirmed implementation or supervisor approval.

## Status snapshot

- Research title: Frequency-Domain Feature Representation for Classical and Hybrid Quantum-Classical Image Classification: A Controlled Comparative Study.
- University schedule: 16 weeks; actual start/end calendar dates to confirm.
- Target: Level 2 (260 planned training runs), fallback 90 core runs, conditional extension up to 320 training runs.
- Current phase: **not confirmed**; proposal prepared, implementation status unknown.
- Reference proposal: Final Graduation Research Proposal.docx, revision 1 dated 29 Dec 2026.
- Protocol: draft-0; freeze date, commit and approval pending.
- Actual experiments/results: none verified by this documentation pack.
- Next task: inspect repository and machine; confirm requirements; start development-only split/feature tests and pilot planning.

## Decision register

| ID | Decision | Status |
|---|---|---|
| D01 | MNIST & Fashion-MNIST core; primary RQ3 on Fashion-MNIST; CIFAR-10 optional. | Proposed in revised proposal |
| D02 | Spatial, log FFT magnitude and selected 8×8 DCT; train-only PCA + standardization + arctan shared by matched classifiers. | Proposed |
| D03 | d=8 main, d=4 fallback; alternate dimension E2, VQC qubits=d; depth 2 reference; E3 depth/entanglement study. | Proposed; pilot-dependent |
| D04 | 10 seeds 42–51, 5 for extra runs; balanced 5-seed fallback; 5,000 training/1,000 validation, official test or approved matched reduction. | Proposed; freeze by Week 5 |
| D05 | Macro F1 primary; paired FFT/DCT vs spatial VQC–MLP gap on Fashion-MNIST. | Proposed |
| D06 | E1/E2/E3/E4a priority; E4b/E5/E6 conditional; no high-pass perturbation in current E5 plan. | Proposed |
| D07 | Modular Python package with config-driven CLI and immutable artifacts. | Engineering suggestion; adapt to existing repository |
| D08 | No physical hardware, no QKD/networking, no claims of quantum advantage, no mandatory app UI. | Scope boundary |
| D09 | Freeze design Week 5, training readiness Week 10, result cutoff Week 12. | Proposed institutional plan |

## Before the main run: open decisions

- [ ] Supervisor approval and university ethics screening/permissions.
- [ ] Confirm actual academic calendar and compute availability.
- [ ] Verify literature sources and novelty; record targeted search and comparison matrix.
- [ ] Pin compatible Python and dependency versions; choose hardware, simulator and gradient method.
- [ ] Freeze validation split seed, stratification algorithm, dataset version/provenance, feature order, PCA solver and random state.
- [ ] Finalize VQC gate order, initialization, dtype and differentiation; exact CNN architecture and optional capacity-matched MLP width(s).
- [ ] Define learning rate, early stopping patience, ties, tuning grid/budget and seed schedule.
- [ ] Record observed pilot time for 4 and 8 qubits; decide approved main dimension, training/test sizes and seed count.
- [ ] Approve E4b/E5/E6 separately; freeze robustness algorithm/noise seed and bootstrap resampling method if used.
- [ ] Freeze protocol commit, manifest and evaluation plan before any final test access.
- [ ] Define artifact retention, sharing, license and publication policy.

## Milestone tracker

| Phase | Status | Evidence link / commit |
|---|---|---|
| 1. Literature / initial feasibility | Not verified | Pending |
| 2. Requirements / design freeze | Not verified | Pending |
| 3. Development / training | Not verified | Pending |
| 4. Testing / evaluation | Not verified | Pending |
| 5. Thesis writing | Not verified | Pending |
| 6. Final revision / defense | Not verified | Pending |

## Pilot recording template

| Date | Config/commit | Hardware/backend | d | N train/val | Epochs | Train/val/inference sec | Peak memory | Validation F1 | Result / notes |
|---|---|---|---:|---|---|---|---|---|---|
| Pending | — | — | — | — | — | — | — | — | No measurements yet |

Forecast template: planned runs by group × measured per-run estimate + tuning + evaluation + contingency. Record available machine-hours, proposed fallback and approving person/date. Only development metrics may inform this decision.

## Session handoff template (append, do not replace history)

### YYYY-MM-DD — short task name
- **Objective / RQ or engineering milestone:**
- **Changes:** files and commit, if available.
- **Verification:** exact commands, test counts/results, affected artifacts (or not run and why).
- **Scientific impact:** no change / requested protocol deviation (decision ID, rationale, approval).
- **Issues:** failures, warnings, limitations, compute estimates.
- **Next action:** one specific, achievable task.
- **Pending decisions / approvals:**

## Protocol freeze record (complete before final test)

- Approved by / date:
- Protocol version and commit:
- Dataset version, split hashes, seeds and budgets:
- Fixed feature, model, tuning, metric and statistical settings:
- Approved experiment manifest and expected counts:
- Optional work approved / excluded:
- Final test authorization (who, when, scope):
- Deviations (date, pre/post test, justification, approval, impact):

## Research evidence conventions

Link claim → experiment/run manifest → actual artifacts → analysis output. Distinguish pilot from final, primary from secondary, and confirmed results from hypotheses. Never mark a task completed without evidence or fill placeholder metrics with invented values.
