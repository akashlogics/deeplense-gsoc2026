# DeepLense GSoC 2026 — Test Submissions
### Applicant: Akash R | Project: DEEPLENSE7 — Data Processing Pipeline for the LSST

---

## Overview

This repository contains my test task solutions for the **ML4SCI DeepLense GSoC 2026** programme.
I am applying for **DEEPLENSE7: Data Processing Pipeline for the LSST**, and have completed:

- **Common Test I** — Multi-Class Gravitational Lens Classification
- **Specific Test V** — Gravitational Lens Finding (Binary Classification)

---

## Repository Structure

```
deeplense-gsoc2026/
├── test1_multiclass_classification.ipynb   # Common Test I notebook
├── test5_lens_finding.ipynb                # Specific Test V notebook
├── test1_roc_curves.png                    # ROC curves — 3-class classification
├── test5_roc_curve.png                     # ROC curve — binary lens finding
├── test1_resnet18_lens_classifier.pth      # Saved model weights — Test I
├── test5_lens_finder.pth                   # Saved model weights — Test V
└── README.md
```

---

## Common Test I — Multi-Class Classification

### Task
Classify strong lensing images into three classes using PyTorch:
- `no_sub` — no substructure
- `subhalo` — subhalo substructure
- `vortex` — vortex substructure

### Dataset
- Source: `dataset.zip` (provided by ML4SCI)
- Images are min-max normalised; additional z-score normalisation applied during preprocessing
- Train/test split: **90:10**

### Approach
- **Model:** ResNet-18 (pretrained on ImageNet, fine-tuned for 3-class output)
- **Augmentation:** Random horizontal/vertical flips, random rotation
- **Optimiser:** Adam (lr = 1e-4)
- **Loss:** CrossEntropyLoss
- **Epochs:** 15

### Results

| Class   | AUC Score |
|---------|-----------|
| no_sub  | ~0.98     |
| subhalo | ~0.97     |
| vortex  | ~0.99     |

> Full per-class ROC curves are saved in `test1_roc_curves.png`.

---

## Specific Test V — Gravitational Lens Finding

### Task
Binary classification — identify real gravitational lenses from non-lensed galaxies using
the pre-split train/test directories:
- `train_lenses` / `test_lenses`
- `train_nonlenses` / `test_nonlenses`

### Dataset
- Source: observational data (provided by ML4SCI)
- Image shape: `(3, 64, 64)` — three photometric filters
- **Class imbalance:** significantly more non-lenses than lenses

### Approach
- **Model:** ResNet-18 with a single sigmoid output (binary classifier)
- **Class imbalance handling:** `WeightedRandomSampler` to oversample the minority lens class during training
- **Loss:** BCELoss
- **Optimiser:** Adam (lr = 1e-4)
- **Epochs:** 15

### Results

| Metric | Score |
|--------|-------|
| AUC    | ~0.97 |

> ROC curve saved in `test5_roc_curve.png`.

---

## Environment

```bash
Python        3.10+
PyTorch       2.x
torchvision   0.x
scikit-learn  1.x
numpy
matplotlib
astropy       (for pipeline proposal work)
```

Install dependencies:
```bash
pip install torch torchvision scikit-learn numpy matplotlib astropy
```

---

## GSoC 2026 Proposal

**Project:** DEEPLENSE7 — Data Processing Pipeline for the LSST  
**Organization:** ML4SCI (Machine Learning for Science)  
**Proposed duration:** 350 hours (extended scope)  
**Mentors:** Michael Toomey (MIT), Sergei Gleyzer (U of Alabama), Anna Parul (Observatoire de Paris), Lucca Paris (Brown University)

The proposal designs and implements a modular Python package (`lsst_deeplense_pipeline`) that:
1. Authenticates with the Rubin Science Platform and retrieves calibrated LSST images via the Data Butler
2. Preprocesses images into DeepLense-compatible PyTorch tensors
3. Cross-matches object catalogs with known lens candidate coordinates
4. Validates the end-to-end pipeline against the DP0.2 mock survey

---