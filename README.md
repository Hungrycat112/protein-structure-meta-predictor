# Protein Structure Meta-Predictor

## Project Overview

This project aims to evaluate and improve protein structure prediction accuracy by comparing three machine learning models: **AlphaFold2, ESMFold, and OmegaFold**.

Our goal is to develop a **meta-predictor** that leverages the strengths of individual prediction models to improve structural accuracy across different protein categories.

We first reproduce published baseline results using experimentally determined protein structures, then investigate whether combining predictions through ensemble learning can improve performance.

## Research Objectives

1. **Baseline Reproduction:** Evaluate AlphaFold2, ESMFold, and OmegaFold against experimentally determined protein structures.
2. **Performance Comparison:** Compare prediction accuracy across monomers, protein complexes, and synthetic proteins.
3. **Meta-Predictor Development:** Explore ensemble learning methods to combine or select predictions from multiple models.
4. **Final Evaluation:** Determine whether the meta-predictor outperforms individual models and published benchmarks.

## Dataset

**Source:** [Hugging Face Protein Dataset](https://huggingface.co/datasets/hyskova-anna/proteins)

The dataset contains experimentally determined protein structures and corresponding predictions from AlphaFold2, ESMFold, and OmegaFold.

### Dataset Composition

| Protein Category | Total | Available |
|---|---:|---:|
| Monomer | 1,000 | 980 |
| Complex | 250 | 245 |
| Synthetic | 103 | 102 |
| **Total** | **1,353** | **1,327** |

The initial dataset audit identified 1,327 protein entries with the required experimental and predicted PDB files.

The complete dataset is hosted on Hugging Face and is not included in this repository due to its size.

## Methodology

### 1. Dataset Exploration

- Download protein structures and metadata from Hugging Face.
- Examine protein categories and structural file organization.
- Identify missing or incomplete entries.
- Visualize dataset composition.

### 2. Baseline Evaluation

We evaluate each model's predicted structure against the corresponding experimental structure.

Our current pipeline uses:

- **Biopython** for parsing PDB structures.
- **Pairwise sequence alignment** for identifying corresponding amino acid residues.
- **Automatic chain matching** based on sequence alignment.
- **Cα RMSD** for measuring structural differences after superposition.

Additional planned evaluation metrics include TM-score, GDT-TS, and lDDT.

### 3. Meta-Predictor Development

We plan to investigate ensemble learning strategies that combine the strengths of AlphaFold2, ESMFold, and OmegaFold.

Potential approaches include model selection and weighted ensemble methods.

### 4. Final Evaluation

The proposed meta-predictor will be compared against the individual models using held-out protein structures and the same structural evaluation metrics.

## Baseline Results

We completed an initial Cα RMSD evaluation across 1,327 protein entries, resulting in 3,981 successful structural comparisons.

| Model | Our Median RMSD (Å) | Published Median RMSD (Å) |
|---|---:|---:|
| AlphaFold2 | 1.321 | 1.300 |
| ESMFold | 1.804 | 1.740 |
| OmegaFold | 2.017 | 1.980 |

**Preliminary findings:**

- AlphaFold2 achieved the lowest median RMSD.
- ESMFold demonstrated intermediate performance.
- OmegaFold had the highest median RMSD.
- The overall ranking was consistent with the published benchmark.

These are preliminary reproduction results. Additional validation of chain matching, alignment coverage, and structural outliers is needed.

## Repository Structure

```text
protein-structure-meta-predictor/
│
├── dataset/
│   ├── proteins.csv
│   ├── chains.csv
│   ├── dataset_audit.csv
│   └── README.md
│
├── notebooks/
│   ├── 01_dataset_exploration.ipynb
│   ├── 02_baseline_evaluation.ipynb
│   └── 03_meta_predictor.ipynb
│
├── results/
│   ├── full_baseline_rmsd.csv
│   └── figures/
│
├── requirements.txt
└── README.md
```

*This represents the intended repository organization. Some files are still being prepared.*

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Hungrycat112/protein-structure-meta-predictor.git
cd protein-structure-meta-predictor
```

### 2. Install dependencies

In Google Colab, install the required packages:

```python
!pip install biopython pandas numpy matplotlib huggingface_hub
```

### 3. Download the dataset

The dataset can be downloaded directly into Google Colab:

```python
from huggingface_hub import login, snapshot_download

login()

dataset_path = snapshot_download(
    repo_id="hyskova-anna/proteins",
    repo_type="dataset",
    local_dir="/content/proteins"
)
```

Hugging Face authentication and dataset access approval may be required.

### 4. Run the notebooks

Open the notebooks in Google Colab and execute the cells sequentially.

The baseline notebook evaluates the three protein structure prediction models and generates RMSD results.

## Technologies

- Python
- Google Colab
- Biopython
- NumPy
- Pandas
- Matplotlib
- Hugging Face
- GitHub

## Current Progress

- [x] Dataset downloaded and explored
- [x] Dataset completeness audit
- [x] Sequence alignment and chain matching
- [x] Initial RMSD benchmark across 1,327 protein entries
- [x] Comparison with published median RMSD
- [ ] TM-score and additional metric evaluation
- [ ] Performance analysis by protein category
- [ ] Meta-predictor implementation
- [ ] Ablation studies
- [ ] Held-out evaluation

## Reference

Hýsková et al. (2026). *Balancing speed and precision in protein folding: a comparison of AlphaFold2, ESMFold, and OmegaFold.*

Dataset: https://huggingface.co/datasets/hyskova-anna/proteins

## Contributors

This is a collaborative research project. Team members can contribute through GitHub branches and pull requests.
