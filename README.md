# RCTR-Net: A Lightweight Residual CNN–Transformer Network for Motion Artifact Correction in Brain MRI

## Overview

RCTR-Net is a parameter-efficient residual CNN–Transformer 
restoration framework developed for image-domain motion 
artifact correction in brain MRI.

The proposed framework integrates convolutional feature 
embedding, transformer-based contextual learning, and residual 
image correction without requiring explicit artifact masks, 
raw k-space measurements, or iterative diffusion sampling.

## Dataset

The experiments were conducted using the publicly available
MR-ART dataset.

Original dataset:
https://openneuro.org/datasets/ds004173

Kaggle dataset:
https://www.kaggle.com/datasets/mdfaisalkarim/mr-art-dataset

Original dataset publication:
https://doi.org/10.1038/s41597-022-01694-8

## Experimental Configuration

| Parameter | Configuration |
|---|---|
| Platform | Kaggle |
| GPU | NVIDIA Tesla T4 |
| Framework | PyTorch 2.11.0+cu130 |
| CUDA | 13.0 |

## Requirements

- Python
- PyTorch
- NumPy
- Pandas
- OpenCV
- Scikit-learn
- Scikit-image
- SciPy
- Matplotlib
- Einops
- Tqdm
- Jupyter Notebook

A CUDA-enabled GPU is recommended for model training.


## Acknowledgements

The authors acknowledge the creators of the MR-ART dataset
and the developers of the open-source libraries and comparative
restoration architectures used in this research.
