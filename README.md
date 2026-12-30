# Frequency-QML Benchmark

**Graduation research project:** Frequency-Domain Feature Representation for Classical and Hybrid Quantum-Classical Image Classification: A Controlled Comparative Study

**Duration:** 16 weeks (VNUK graduation project).  
**Research orientation:** Level 2 as the main target; Level 3 if feasible.  
**Status:** Repository documentation and proposed protocol; implementation, pilots and approvals must be recorded as they occur.

## What we are investigating

Do frequency-domain features change the *relative* suitability of simulated hybrid quantum-classical classifiers versus classical models at tightly constrained input dimensions? We compare normalized spatial pixels, log FFT magnitude and selected signed DCT coefficients, all reduced to the same 4 or 8 features. The goal is an evidence-based comparison, not a demonstration that quantum methods must win.

The primary research question is whether the difference in macro F1 between VQC and MLP changes when spatial features are replaced by FFT or DCT features. MNIST and Fashion-MNIST are core datasets; Fashion-MNIST is the primary evaluation dataset for the interaction. CIFAR-10 is a conditional RGB extension.

## Experimental pipeline

```mermaid
flowchart TD
    A[Benchmark images] --> B[Shared train / validation / held-out test indices]
    B --> C[Spatial pixels]
    B --> D[Log FFT magnitude]
    B --> E[Selected signed DCT coefficients]
    C --> F[Train-only PCA + standardization + arctan]
    D --> F
    E --> F
    F --> G[RBF-SVM]
    F --> H[MLP]
    F --> I[Simulated hybrid VQC]
    B --> J[Separate full-image CNN reference]
    G --> K[Saved predictions, metrics and costs]
    H --> K
    I --> K
    J --> K
    K --> L[Paired effects, uncertainty, figures and thesis]
```

FFT and DCT are classical feature transforms, not quantum Fourier transforms. The VQC is simulated on classical hardware; simulator runtime is not quantum hardware speedup.

## Scope

| Level | Experiments | Target runs | Status |
|---|---|---:|---|
| 1 | Balanced E1 minimum, 5 shared repetitions | 90 | Fallback only |
| 2 | E1 (180), E2 (45), E3 (15), E4a (20) | 260 | Primary target, subject to pilot |
| 2 + capacity control | Add E4b parameter-comparable MLP | 275 | Conditional |
| 3 | Above + E5 robustness (inference) + E6 CIFAR-10 (45) | 320 | Optional |

Training run counts exclude development pilots and tuning. The design is frozen by Week 5 based on feasibility and supervisor approval, and results are finalized by Week 12. Report any approved reduction rather than attempting to force the full target.

## Documents

| File | Purpose |
|---|---|
| [AGENTS.md](AGENTS.md) | Repository-wide instructions for Codex and future coding sessions |
| [Research protocol](docs/RESEARCH_PROTOCOL.md) | Authoritative working specification of hypotheses, datasets, transforms, models, experiment matrix, analysis and integrity |
| [Implementation plan](docs/IMPLEMENTATION_PLAN.md) | Proposed directory structure, config contract, testing, artifacts, week-by-week coding and milestone acceptance |
| [Research log](docs/RESEARCH_LOG.md) | Decisions, progress, approvals, unresolved questions, session handoff |

## Getting started

1. Obtain supervisor approval and confirm departmental ethics screening requirements.
2. Create/inspect the Git repository. Put these files in the root and `docs/` as shown in the implementation plan.
3. Install a supported Python environment; verify CPU/RAM/device and compatible packages. Prefer isolated virtual environments.
4. Build deterministic data splits and feature pipelines with synthetic tests first.
5. Implement classical baselines and a differentiable VQC; use train/validation-only pilots to estimate runtime and convergence.
6. Freeze the approved protocol, run balanced training, audit artifacts, and only then evaluate held-out images.
7. Analyze paired effects and costs; write thesis throughout, then prepare the defense and a publication roadmap if justified.

The package, commands, configs and outputs described here are a proposed implementation, not yet verified executable. See the implementation plan for concrete tasks. Do not install dependencies or run full sweeps automatically merely because the documents describe them.

## Expected deliverables

- Tested, configurable Python benchmark with reproducible data handling and model definitions.
- Experiment records, resolved configs, environment, checkpoints, predictions, metrics and cost measurements.
- Analysis scripts, paper-quality plots, tables, ablation and sensitivity evidence, limitations and reproducibility instructions.
- Graduation thesis and defense; a manuscript or development plan if findings and novelty warrant it.

## Source and decisions

Based on the updated Final Graduation Research Proposal (29 December 2026, revision 1) and the associated 16-week upgrade notes. The proposal takes precedence over the earlier suggestions. Research novelty, engineering choices and runtime estimates remain provisional until literature review, profiling and supervisor approval. See the decision log.
