# Protein Structure Meta-Predictor

## Overview

This project aims to improve protein structure prediction by integrating **AlphaFold2, ESMFold, and OmegaFold** through ensemble learning.

We first reproduce published benchmarks from [Hýsková et al. (2026)](https://doi.org/10.3389/fgene.2025.1715037), then develop a meta-predictor for structural quality estimation and model selection.

## Research Objectives

1. Evaluate the baseline performance of AlphaFold2, ESMFold, and OmegaFold.
2. Compare prediction accuracy across protein categories.
3. Develop a meta-predictor using protein features and model confidence scores.
4. Evaluate the meta-predictor against existing methods.

## Dataset

**Source:** [Hugging Face Protein Dataset](https://huggingface.co/datasets/hyskova-anna/proteins)

The dataset contains experimentally determined protein structures and corresponding model predictions.

| Category | Available Structures |
|---|---:|
| Monomers | 980 |
| Small complexes | 245 |
| De novo proteins | 102 |
| **Total** | **1,327** |

## Methodology

- **Structural Evaluation:** Sequence alignment, chain matching, RMSD, and TM-score.
- **Machine Learning:** LightGBM regression with and without pLDDT.
- **Metrics:** MSE, R², ROC-AUC, and F1.
- **Future Work:** Meta-predictor development and ablation testing.

## Preliminary Results

| Model | Our Median RMSD (Å) | Published (Å) |
|---|---:|---:|
| AlphaFold2 | 1.321 | 1.300 |
| ESMFold | 1.804 | 1.740 |
| OmegaFold | 2.017 | 1.980 |

Our RMSD results closely approximate the published benchmark. Initial LightGBM models also demonstrated broadly comparable performance when pLDDT was included, although the evaluation protocol differs from the published study.

## Repository Structure

```text
protein-structure-meta-predictor/
├── dataset/
├── notebooks/
│   └── 01_dataset_exploration.ipynb
└── README.md
```

## Getting Started

Open `01_dataset_exploration.ipynb` in Google Colab and run the cells sequentially.

Install dependencies:

```python
!pip install biopython pandas numpy matplotlib huggingface_hub tmtools lightgbm scikit-learn
```

The full dataset is downloaded from Hugging Face and is not stored in this repository.

## Progress

- [x] Dataset exploration
- [x] RMSD baseline evaluation
- [x] Initial TM-score and LightGBM benchmarking
- [ ] Validate evaluation methodology
- [ ] Meta-predictor development
- [ ] Ablation testing and final evaluation

## Reference

Hýsková et al. (2026). *Balancing speed and precision in protein folding: a comparison of AlphaFold2, ESMFold, and OmegaFold.*

https://doi.org/10.3389/fgene.2025.1715037
