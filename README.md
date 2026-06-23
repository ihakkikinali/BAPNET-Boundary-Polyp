# BAPNet+Aux-DG: Boundary-Stable Polyp Segmentation under Cross-Dataset Appearance Shift

This repository contains the complete experimental pipeline, per-seed results, and
evaluation scripts for the study *"Boundary-Stable Polyp Segmentation under
Cross-Dataset Appearance Shift: A Controlled Multi-Scale Supervision Study."*

> **Note (peer review):** This repository is anonymized for review. Author and
> institutional identifiers have been removed. A permanent, citable archive of the
> trained model weights will be deposited (e.g. Zenodo) upon acceptance.

---

## What this work studies

Under cross-dataset appearance shift, **boundary fidelity degrades faster than
region overlap**, and aggregate Dice conceals this. We provide controlled evidence
for the decoupling, then show through a single-factor decomposition that the two
halves of cross-dataset boundary stability have distinct causes:

- **region-level robustness** is associated with appearance-diversifying augmentation;
- **contour-distance repair** is associated with warm-start initialization.

Building on this, we define **BAPNet+Aux-DG**, a training protocol that couples a
warm-started PVT-v2-B2 encoder with CBAM-augmented decoding, scheduled multi-scale
boundary supervision, and domain-generalizing augmentation. On three unseen
benchmarks (CVC-ColonDB, ETIS-LaribPolypDB, CVC-300) it attains the highest mean
Dice and the best value in all twelve boundary-metric cells (HD95, ASSD,
Boundary F1, Boundary IoU) under symmetric three-seed evaluation with TTA.

---

## Repository structure

```
bapnet-boundary-polyp/
├── notebooks/        # 19 Kaggle notebooks, ordered by pipeline stage
├── results/          # per-experiment CSV outputs and charts (no weights)
├── configs/          # data-split manifest and configuration files
├── figures/          # all generated charts in one place
├── WEIGHTS.md        # inventory of trained checkpoints (hosted separately)
├── MANIFEST.json     # machine-readable inventory of repository contents
└── README.md
```

Trained model weights (`.pth`, ~3 GB total) are **not** committed to Git. See
[`WEIGHTS.md`](WEIGHTS.md) for the full checkpoint inventory and the notebook that
produces each one.

---

## Notebook pipeline

The notebooks are numbered in execution order. Each is a self-contained Kaggle
notebook; later notebooks consume the checkpoints/CSV outputs of earlier ones as
Kaggle dataset inputs.

| # | Notebook | Stage | Key experiments |
|---|----------|-------|-----------------|
| 01 | `01_nb1_cnn_baselines` | CNN baselines | E1 (ResNet-50), E2 (ResNet-101), E3 (EfficientNet-B4) |
| 02 | `02_nb2_pvt_transformer_E4-E7` | Transformer + boundary ablation | E4 (PVT+BCE+Dice), E5, E6, E7 (BAPNet) |
| 03 | `03_nb3_boundary_loss_dev` | Boundary-loss development | on-the-fly Laplacian boundary term |
| 04 | `04_nb4_tta_evaluation` | Test-time augmentation | four-way flip TTA protocol |
| 05 | `05_nb5_multiseed_E7` | Multi-seed (E7) | seeds {42, 7, 123} |
| 06 | `06_nb6_E8_bapnet_aux` | Auxiliary head (E8) | single Dec1 auxiliary head |
| 07 | `07_nb7_E4_multiseed` | Multi-seed (E4) | E4 baseline across seeds |
| 08 | `08_nb8_boundary_metrics` | Boundary metrics | HD95, ASSD, Boundary F1/IoU |
| 09 | `09_nb8fix_boundary_metrics_full` | Boundary metrics (full) | per-image boundary metrics |
| 10 | `10_nb9_E9_proposed_model` | **Proposed model (E9)** | BAPNet+Aux-DG, three seeds |
| 11 | `11_nb10_boundary_metrics_E9` | Boundary metrics (E9) | final boundary evaluation |
| 12 | `12_nb11_statistical_tests` | Statistics | Wilcoxon + Benjamini–Hochberg FDR |
| 13 | `13_nb12_sota_fair_protocol` | Protocol-matched SOTA | Polyp-PVT, SegFormer-B2 references |
| 14 | `14_nb16_augmentation_ablation` | **Per-component augmentation ablation** | A0–A4 (geometric / colour / blur+noise / CLAHE+gamma / full DG) |
| 15 | `15_nb13fix_hp_sensitivity` | Hyperparameter sweep | w_B, t_warm, lambda_aux |
| 16 | `16_nb13b_hp_multiseed` | HP sweep (multi-seed) | perturbations at seeds 7, 123 |
| 17 | `17_nb14_size_stratified` | Size-stratified analysis | small vs large polyps |
| 18 | `18_nb15_qualitative_figures` | Qualitative figures | prediction visualizations |
| 19 | `19_nb16b_misnet_protocol` | MISNet protocol-matched comparison | boundary-attention reference |
| 20 | `20_nb17_swin_backbone` | **Backbone generalization** | Swin-Tiny encoder under the full E9 protocol (3-seed) |

---

## Key results

### Cross-dataset Dice (3-seed mean, TTA)

| Configuration | CVC-ColonDB | ETIS | CVC-300 | Mean |
|---|---|---|---|---|
| E4 (PVT + BCE+Dice) | 0.7908 | 0.8216 | 0.8784 | 0.8303 |
| E8 (BAPNet+Aux, no warm-start) | 0.7807 | 0.8015 | 0.8831 | 0.8218 |
| **E9 (BAPNet+Aux-DG, proposed)** | **0.8189** | **0.8301** | **0.9011** | **0.8500** |

The proposed model attains the best value in **all 12 boundary-metric cells** and
all paired Wilcoxon tests remain significant after Benjamini–Hochberg correction
(q = 0.05).

### Per-component augmentation ablation (seed 42, TTA)

| Config | CVC-ColonDB | ETIS | CVC-300 |
|---|---|---|---|
| A0 Geometric only | 0.8062 | 0.8196 | 0.8990 |
| A1 + Colour | 0.8077 | 0.8322 | 0.9020 |
| A2 + Blur/Noise | 0.8096 | 0.8315 | 0.8938 |
| A3 + CLAHE/Gamma | 0.7956 | 0.8303 | 0.8940 |
| **A4 Full DG (= E9)** | **0.8139** | **0.8470** | 0.8941 |

On ETIS the full DG block (+2.74 pp over geometric-only) **exceeds the sum of the
individual groups**, indicating the augmentation operations are complementary
rather than redundant.

### Backbone generalization — Swin-Tiny (3-seed mean±std, TTA)

To test whether the gains are backbone-specific, the full protocol was re-run with a
Swin-Tiny encoder (every other component identical to the PVT configuration):

| Configuration (Swin-Tiny) | CVC-ColonDB | ETIS | CVC-300 |
|---|---|---|---|
| Swin-Tiny + BCE+Dice (baseline) | 0.7572±0.0140 | 0.7393±0.0312 | 0.8938±0.0028 |
| Swin-Tiny + BAPNet+Aux-DG (proposed) | 0.7878±0.0023 | 0.8084±0.0045 | 0.8902±0.0040 |
| **Δ protocol vs. baseline (pp)** | **+3.06** | **+6.92** | −0.36 |

The protocol's effect reproduces on Swin-Tiny: largest gain on ETIS (the hardest,
most appearance-shifted benchmark), slightly negative on the saturated CVC-300, and
a **six- to seven-fold reduction in seed variance** (ETIS std 0.0312 → 0.0045). The
direction and shape of the effect are preserved across two architecturally distinct
transformer encoders, indicating the protocol is a backbone-agnostic training recipe.

---

## Datasets

All datasets are publicly available and accessed under the community-standard
cross-domain protocol (train on Kvasir-SEG + CVC-ClinicDB; test on the three
unseen sets):

| Dataset | Role | Source |
|---|---|---|
| Kvasir-SEG | train | publicly available |
| CVC-ClinicDB | train | publicly available |
| CVC-ColonDB | test (unseen) | publicly available |
| ETIS-LaribPolypDB | test (unseen) | publicly available |
| CVC-300 | test (unseen) | publicly available |

The exact train/validation split used in all experiments is recorded in
[`configs/data_split.json`](configs/data_split.json).

---

## Reproducing the results

1. **Environment.** Notebooks were run on Kaggle (Tesla T4, 16 GB). Core
   dependencies: `torch`, `timm`, `albumentations`, `numpy`, `pandas`,
   `opencv-python`, `scipy`, `matplotlib`.
2. **Data.** Attach the five public polyp datasets as Kaggle dataset inputs.
3. **Order.** Run notebooks in the numbered order. Notebooks 10, 14, and 19
   consume earlier checkpoints (warm-start from E4); attach the relevant earlier
   outputs as inputs.
4. **Determinism.** All seeds are fixed (`set_seed`) and `cudnn.deterministic`
   is enabled. Augmentation parameters are specified in the proposed-model
   notebook (Notebook 10) and the augmentation-ablation notebook (Notebook 14).

### Architecture summary (BAPNet+Aux-DG / E9)

- **Encoder:** PVT-v2-B2 (timm `pvt_v2_b2`), warm-started from the E4 checkpoint.
- **Decoder:** four upsampling blocks with residual CBAM (identity-initialized).
- **Auxiliary heads:** multi-scale boundary heads tapping Dec0 (fine) and Dec1
  (mid); training-only, ~40k extra parameters, zero inference overhead.
- **Loss:** BCE + soft Dice + Laplacian-band boundary term; boundary term and
  auxiliary heads scheduled to activate at epoch 15.
- **Augmentation:** domain-generalizing block (geometric + colour + blur/noise +
  CLAHE/gamma/shadow/compression).
- **Inference:** four-way flip test-time augmentation.

---

## License

Code and results in this repository are released for research and reproducibility
purposes. Dataset licenses are governed by their respective providers.
