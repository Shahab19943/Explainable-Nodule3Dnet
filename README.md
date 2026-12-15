
# Explainable Nodule3DNet

An explainable 3D deep learning approach for lung nodule classification and segmentation using the LUNA16 dataset, with 3D Supervoxel-LIME for model interpretability.

## Overview

This repository presents Explainable Nodule3DNet, a multi-task 3D deep learning approach designed for lung nodule classification and segmentation from computed tomography (CT) images.

The proposed approach integrates 3D feature learning, simultaneous classification and segmentation, and 3D Supervoxel-LIME to provide interpretable explanations of model predictions.

The experiments are conducted using the publicly available LUNA16 dataset.

## Methodology

The overall methodology consists of the following stages:

1. LUNA16 dataset preparation and preprocessing.
2. Extraction of 3D CT patches and corresponding segmentation masks.
3. Multi-task learning using the proposed Nodule3DNet architecture.
4. Lung nodule classification and segmentation.
5. Model interpretation using 3D Supervoxel-LIME.
6. Quantitative and qualitative performance evaluation.

### Methodology Diagram

![Nodule3DNet Methodology](figures/methodology.png)

## Qualitative Results

### 1. Qualitative Segmentation Performance

Qualitative performance of tuned segmentation results on different test samples, illustrating the agreement between ground-truth masks and predicted segmentation regions.

![Qualitative Segmentation Results](figures/segmentation_results.png)

### 2. 3D Supervoxel-LIME Explanations

3D Supervoxel-LIME explanations for representative Nodule3DNet test samples, highlighting the contributions of individual supervoxels to the model predictions.

![3D Supervoxel-LIME Explanations](figures/supervoxel_lime.png)

### 3. Segmentation and Explainability Results

Segmentation results and corresponding 3D Supervoxel-LIME explanations for five representative test patches.

![Combined Segmentation and Explainability Results](figures/combined_results.png)

## Dataset

This study uses the publicly available LUNA16 dataset.

Dataset: [LUNA16 Grand Challenge](https://luna16.grand-challenge.org/)

The dataset contains chest CT scans with annotated pulmonary nodules.

Please refer to the official dataset website for access and usage conditions.

## Proposed Contributions

- Multi-task 3D deep learning for lung nodule classification and segmentation.
- Joint learning of classification and segmentation features.
- 3D Supervoxel-LIME for interpreting model predictions.
- Qualitative and quantitative evaluation of segmentation and explainability.

## Code Availability

The complete source code and implementation details will be made available in this repository upon acceptance of the associated research manuscript.

## Citation

If you use this work in your research, please cite the associated publication once it becomes available.

## Acknowledgements

The authors acknowledge the developers of the LUNA16 dataset for making the dataset publicly available for research purposes.
