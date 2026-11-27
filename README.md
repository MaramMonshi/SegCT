
# SegCT

[![DOI](https://img.shields.io/badge/DOI-10.1177%2F09287329261510720-blue)](https://doi.org/10.1177/09287329261510720)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Official code repository for:

**Does Anatomical Text Conditioning Improve Free-Text Segmentation of 3D Chest CT Findings? A Controlled Ablation Study**

Maram Mahmoud A. Monshi  
*Technology and Health Care*, 2026.

**Published:** 27 November 2026  
**DOI:** [10.1177/09287329261510720](https://doi.org/10.1177/09287329261510720)  
**Paper:** [Sage Journals](https://doi.org/10.1177/09287329261510720)

## Overview

SegCT compares a CT-only 3D U-Net with anatomical chain-of-thought (CoT) and combined CoT/finding-text conditioning. Text-conditioned models use either binary bag-of-words (BoW) vectors or frozen BioBERT embeddings.

Anatomical CoT traces are supplied by the dataset; the models do not generate reasoning traces.

This repository provides the code for data preparation, model training, inference, evaluation, and supplementary analyses to support research reproducibility.

## Repository structure

- `process/`: construct case/finding metadata, local splits, and the BoW vocabulary
- `training/`: five model training notebooks
- `inference/`: official public validation inference for the three primary models and the two BioBERT models
- `evaluation/`: original ReXGroundingCT evaluator and source attribution
- `analysis/`: training convergence, split-distribution, and post-hoc bottleneck analyses

## Data

The experiments use [ReXGroundingCT](https://huggingface.co/datasets/rajpurkarlab/ReXGroundingCT), derived from [CT-RATE](https://huggingface.co/datasets/ibrahimhamamci/CT-RATE).

ReXGroundingCT contains finding-level 3D masks, report descriptions, and anatomical CoT text. Data are not redistributed in this repository.

- [ReXGroundingCT dataset](https://huggingface.co/datasets/rajpurkarlab/ReXGroundingCT)
- [CT-RATE dataset](https://huggingface.co/datasets/ibrahimhamamci/CT-RATE)
- [ReXGroundingCT benchmark](https://rexrank.ai/ReXGroundingCT/challenge.html)

The preprocessing notebook expects the CT volumes under `ctrate/` and the ReXGroundingCT files under `rexgroundingct/` within a shared dataset directory.

The notebooks use the original local `~/dataset` (or `/dataset`) layout and `~/SegCT_runs` for model outputs. Adapt the initial configuration or mount cell if using another machine.

## Environment

The package versions in `requirements.txt` match the `~/venv` environment exported from the SegCT VM on 19 November 2026. This snapshot has not been verified as the exact environment used for the published training runs.

Install a compatible PyTorch/CUDA build for your hardware, then install the dependencies:

```bash
pip install -r requirements.txt
```

## Reproducing the experiments

1. Run `process/prepare_data.ipynb` to generate the local split artifacts and shared BoW vocabulary.
2. Run each notebook in `training/`. Training uses 10 epochs, batch size 16, AdamW at 1e-4, and an input shape of 64 × 96 × 96. Each execution trains at most one epoch by default and resumes from the saved checkpoint.
3. Run `inference/official_validation.ipynb` for SegCT-Base, SegCT-CoT (BoW), and SegCT-CoTF (BoW), then `inference/official_validation_biobert.ipynb` for the two BioBERT variants. These notebooks use the best saved checkpoints and `evaluation/rexrank_eval.py`.
4. Use `analysis/` to regenerate supplementary analyses from the existing outputs.

The original study used a 90/10 patient-wise local split (seed 42) from 2,992 official training CT cases: 2,698 local training and 294 local validation cases.

The official public validation evaluation used 50 CT cases and 115 findings. The private test set was not used.

## Official public validation results

| Model | Global Dice | HIT rate | Instance precision | Instance recall | Instance F1 |
| --- | ---: | ---: | ---: | ---: | ---: |
| SegCT-Base | **0.066** | **0.174** | **0.226** | **0.084** | **0.122** |
| SegCT-CoT (BoW) | 0.058 | 0.148 | 0.141 | 0.061 | 0.085 |
| SegCT-CoT (BioBERT) | 0.051 | 0.139 | 0.222 | 0.056 | 0.089 |
| SegCT-CoTF (BoW) | 0.054 | 0.139 | 0.186 | 0.072 | 0.104 |
| SegCT-CoTF (BioBERT) | 0.050 | 0.122 | 0.208 | 0.051 | 0.082 |

Values are rounded as reported in the accepted manuscript. None of the tested bottleneck text-conditioning variants exceeded the CT-only reference on the official public validation split.

## Checkpoints

Trained weights and medical image volumes are not included.

Preserve the original `best` and `last` checkpoint files before rerunning any training notebook. The uploaded notebooks already contain outputs from the completed 10-epoch runs.

Rerunning is not needed merely to use this cleaned release, but fresh inference requires the existing trained checkpoints and data.

## Evaluation code

`evaluation/rexrank_eval.py` comes from the ReXGroundingCT dataset, not from SegCT. See [`evaluation/SOURCE.md`](evaluation/SOURCE.md) for attribution and upstream licensing.

## Citation

If you use this repository or build upon this work, please cite:

```bibtex
@article{monshi2026segct,
  author  = {Monshi, Maram Mahmoud A.},
  title   = {Does Anatomical Text Conditioning Improve
             Free-Text Segmentation of {3D} Chest {CT}
             Findings? A Controlled Ablation Study},
  journal = {Technology and Health Care},
  year    = {2026},
  doi     = {10.1177/09287329261510720},
  url     = {https://doi.org/10.1177/09287329261510720}
}
```

Citation metadata is also available in [`CITATION.cff`](CITATION.cff).

## License

The original SegCT code is released under the [MIT license](LICENSE). The upstream evaluation script and datasets retain their own terms.

For research use only; not validated for clinical use.
