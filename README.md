# NEUROAUDIT

> **Reproducibility & Statistical-Rigor Audit of Published Brain-MRI Deep Learning Papers**  
> *Department of Artificial Intelligence & Machine Learning • VIT Chennai (2026)*

## Overview

**NEUROAUDIT** is an interactive computational research platform that investigates whether published neuroimaging deep learning claims (ADNI, BraTS, OASIS, AIBL) withstand independent empirical verification. 

Rather than proposing another architecture, NEUROAUDIT audits the foundational methodology of existing studies across:
1. **Data Leakage & Boundaries**: Subject identity overlap, longitudinal contamination, and pre-split scaling leakage.
2. **Statistical Inferential Rigor**: Non-parametric bootstrap 95% confidence intervals, paired hypothesis testing, and multiple comparison corrections (Bonferroni, Benjamini-Hochberg FDR).
3. **Metric Integrity**: Class imbalance penalties, sensitivity/specificity tradeoffs, and BraTS sub-region Dice overlaps.
4. **Independent Computational Reproduction**: Standardized MONAI/PyTorch CUDA container runtime logs and performance parity deltas ($\Delta$).
5. **Cryptographic Evidence Archival**: 12-Module Evidence Dossiers with SHA-256 verification manifests.

## Structure

```
├── neuroaudit/
│   ├── index.html       # Research platform interface
│   ├── script.js        # Audit intelligence engine & simulation harnesses
│   ├── style.css        # Scientific dark-mode design system
│   └── assets/          # SVG vectors and visual assets
├── vercel.json          # Deployment routing configuration
└── index.html           # Root redirect
```

## Local Setup

Simply open `neuroaudit/index.html` in any modern web browser or serve locally:

```bash
npx serve .
```

## Deployment

Deployable directly via Vercel:

```bash
npx vercel --prod
```
