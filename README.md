# Protein Structure Meta-Predictor

## Overview

This project aims to improve protein structure prediction by integrating **AlphaFold2, ESMFold, and OmegaFold** through ensemble learning.

We first reproduce published benchmarks from [Hýsková et al. (2026)](https://doi.org/10.3389/fgene.2025.1715037), then develop a meta-predictor to improve structural quality estimation and model selection.

## Research Objectives

1. Reproduce baseline performance of AlphaFold2, ESMFold, and OmegaFold.
2. Compare prediction accuracy across different protein categories.
3. Develop a meta-predictor using protein features and model confidence scores.
4. Evaluate whether the meta-predictor outperforms existing methods.

## Dataset

**Source:** [Hugging Face Protein Dataset](https://huggingface.co/datasets/hyskova-anna/proteins)

The dataset contains experimentally determined protein structures and predictions from all three models.

| Category | Available Structures |
|---|---:|
| Monomers | 980 |
| Small complexes | 245 |
| De novo proteins | 102 |
| **Total** | **1,327** |

The published study evaluated 1,337 protein chains, including multiple chains from some complexes.

## Methodology

- **Structural Evaluation:** Sequence alignment, chain matching, RMSD, and TM-score using Biopython and tmtools.
- **Machine Learning:** LightGBM regression to predict TM-score using protein features, with and without pLDDT.
- **Evaluation Metrics:** MSE, R², ROC-AUC, and F1.
- **Meta-Predictor:** Planned ensemble approach integrating predictions from multiple models.

## Preliminary Results

### RMSD Benchmark

| Model | Our Median RMSD (Å) | Published (Å) |
|---|---:|---:|
| AlphaFold2 | 1.321 | 1.300 |
| ESMFold | 1.804 | 1.740 |
| OmegaFold | 2.017 | 1.980 |

Our RMSD results closely approximate the published benchmark.

### LightGBM Benchmark

We trained LightGBM models with and without pLDDT and compared their performance against Supplementary Table S2 of the published study.

Models incorporating pLDDT achieved broadly comparable performance, while larger differences were observed without pLDDT.

These results represent a simplified reproduction; differences in features and evaluation protocols may affect comparability.

## Getting Started

Install dependencies in Google Colab:

```python
!pip install biopython pandas numpy matplotlib huggingface_hub tmtools lightgbm scikit-learn
```

Download the dataset:

```python
from huggingface_hub import snapshot_download

dataset_path = snapshot_download(
    repo_id="hyskova-anna/proteins",
    repo_type="dataset",
    local_dir="/content/proteins"
)
```

Run the notebooks in the `notebooks/` directory. The full dataset is not stored in GitHub.

## Progress

- [x] Dataset exploration and preprocessing
- [x] RMSD benchmark reproduction
- [x] Initial TM-score and LightGBM evaluation
- [x] Comparison with published benchmarks
- [ ] Validate evaluation methodology
- [ ] Develop meta-predictor
- [ ] Ablation testing and final evaluation

## Reference

Hýsková et al. (2026). *Balancing speed and precision in protein folding: a comparison of AlphaFold2, ESMFold, and OmegaFold.*

https://doi.org/10.3389/fgene.2025.1715037
