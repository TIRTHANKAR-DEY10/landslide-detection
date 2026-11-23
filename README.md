# Pixel-Wise Landslide Detection: Deep Learning vs. Classical Machine Learning

## Project Overview
This repository contains a rigorous empirical evaluation of binary landslide semantic segmentation. The project conducts a controlled, six-stage ablation study to evaluate the impact of feature band augmentation (NDVI/NDWI), channel attention, and decoder capacity. Crucially, it benchmarks high-capacity convolutional architectures against classical machine learning models utilizing hand-engineered spatial features.

**Note:** This code was originally developed and executed in a Kaggle environment. You may notice Kaggle-specific file paths (e.g., `WORK_DIR = "/kaggle/working"`) in the notebook, which will need to be updated to local relative paths if running on a local machine.

## Dataset
The project utilizes the **Landslide4Sense** benchmark dataset, hosted on Kaggle by Tek Bahadur Kshetri. 
* **Dataset Link:** [Kaggle Dataset: Landslide4Sense](https://www.kaggle.com/datasets/tekbahadurkshetri/landslide4sense)
* **Structure:** 3,799 multi-spectral patches (128x128 pixels).
* **Channels:** 14 stacked bands consisting of 12 Sentinel-2 optical bands and 2 ALOS PALSAR topographic channels (slope and Digital Elevation Model).
* **Challenge:** Severe class imbalance, with landslide pixels constituting only ~2.1% of all pixels.

*(Note: The dataset is not included in this repository due to size constraints. Please download it directly from the source linked above).*

## Models Evaluated
The study compares two distinct modeling pipelines under an identical 80/10/10 data split:

**1. Deep Learning Pipeline**
* Evaluated U-Net and U-Net++ decoders with an ImageNet-pretrained ResNet-50 encoder, including variants with squeeze-and-excitation (SE) channel attention.
* Introduced a novel terrain-focused input-channel attention gate to apply a geomorphologically-motivated prior toward slope and elevation bands.

**2. Classical Machine Learning Pipeline**
* Evaluated Logistic Regression, Random Forest, LightGBM, and a Soft-Voting Ensemble.
* Hand-engineered a 48-dimensional per-pixel feature vector that captures spatial context using 3x3 local neighborhood texture summaries (means and standard deviations).

## Key Findings & Results
Because of the extreme class imbalance, standard Accuracy and ROC-AUC metrics were discarded as they provide overly optimistic assessments. Model selection was strictly gated using F1-score, mean Intersection over Union (mIoU), and Precision-Recall AUC (PR-AUC).

* **Best Deep Model (U-Net++):** Achieved an F1-score of 0.7615, an mIoU of 0.6148, and a PR-AUC of 0.8400. Multi-scale feature fusion proved critical for reconstructing complex landslide boundaries across varying spatial scales.
* **Best Classical Model (RF + LightGBM Soft-Vote):** Achieved an F1-score of 0.7405 and a PR-AUC of 0.8190. 
* **Conclusion:** Per-pixel spectral and topographic cues dominate the discriminative signal at this scale. Non-spatial decision tree ensembles, when fed local neighborhood statistics, performed within ~0.02 F1 of the best deep network, providing a highly competitive and computationally efficient baseline.
