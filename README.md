# pavia-university-anova-knn
# Pavia University Hyperspectral Classification Using ANOVA and KNN

## Overview

This project focuses on hyperspectral image classification using the **Pavia University scene** and investigates the effectiveness of **ANOVA F-value feature selection** combined with a **K-Nearest Neighbors (KNN)** classifier.

The main objective is to identify the most informative spectral bands and evaluate their effectiveness for land-cover classification.

## Dataset

The Pavia University hyperspectral scene was acquired by the **ROSIS (Reflective Optics System Imaging Spectrometer)** sensor.

The dataset contains:

* Hyperspectral image: `PaviaU.mat`
* Ground-truth labels: `PaviaU_gt.mat`
* 9 land-cover classes
* Visible and near-infrared spectral information

### Land-Cover Classes

1. Asphalt
2. Meadows
3. Gravel
4. Trees
5. Painted Metal Sheets
6. Bare Soil
7. Bitumen
8. Self-Blocking Bricks
9. Shadows

## Methodology

The workflow consists of the following steps:

1. Load the hyperspectral image and ground-truth data.
2. Reshape the hyperspectral cube into a pixel-by-band matrix.
3. Apply **ANOVA F-value feature selection**.
4. Select the 10 most informative spectral bands.
5. Split the dataset into training and testing subsets using an 80/20 split.
6. Train a **KNN classifier** with `k = 5`.
7. Evaluate the classification accuracy.
8. Generate a classification map for the entire image.

## Feature Selection

ANOVA F-value evaluates the statistical differences between classes for each spectral feature.

The 10 selected bands were:

```text
9, 10, 11, 12, 13, 14, 15, 16, 17, 18
```

## Classification

The selected spectral features were classified using:

```text
Classifier: K-Nearest Neighbors (KNN)
Number of neighbors: 5
Train/Test split: 80/20
Random state: 42
```

## Results

The achieved classification accuracy was:

| Method              |   Accuracy |
| ------------------- | ---------: |
| ANOVA F-value + KNN | **78.04%** |

The resulting classification map represents the spatial distribution of the nine land-cover classes.

## Technologies

* Python
* NumPy
* SciPy
* Scikit-learn
* Matplotlib
* Seaborn
* MATLAB `.mat` data

## Project Structure

```text
pavia-university-anova-knn/
│
├── README.md
├── anova_knn.py
│
├── data/
│   └── README.md
│
└── results/
    └── classification_map.png
```

> The original hyperspectral dataset is not included in this repository.

## How to Run

Install the required Python packages:

```bash
pip install numpy scipy matplotlib seaborn scikit-learn
```

Place the following files in the appropriate data directory:

```text
PaviaU.mat
PaviaU_gt.mat
```

Then run:

```bash
python anova_knn.py
```

## Objective

This project demonstrates how statistical feature selection can be used to reduce the dimensionality of hyperspectral data before applying a machine-learning classification algorithm.

---

**Keywords:** Hyperspectral Remote Sensing · Pavia University · ROSIS · ANOVA · Feature Selection · KNN · Image Classification · Remote Sensing · Machine Learning
