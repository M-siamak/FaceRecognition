# Face Recognition using PCA on LFW Dataset

This repository contains a Jupyter notebook that demonstrates how to perform **face recognition** on the **Labeled Faces in the Wild (LFW)** dataset using **Principal Component Analysis (PCA)** for dimensionality reduction. The notebook involves loading the dataset, preprocessing it, performing PCA, and visualizing the results.

## Overview

The notebook covers the following steps:
1. **Loading the LFW Dataset**: The **LFW dataset** is loaded using **Scikit-learn's `fetch_lfw_people`** function. This dataset contains face images and corresponding labels for multiple individuals.
2. **Preprocessing the Data**: 
   - The dataset is filtered to include only a selected subset of individuals.
   - Features are extracted and standardized.
3. **Dimensionality Reduction with PCA**: **PCA** is applied to reduce the feature space from the original pixel dimensions to a lower number of components, retaining most of the variance in the data.
4. **Visualization**: 
   - The dimensions of the images and the PCA-transformed features are displayed for inspection.
   - The impact of dimensionality reduction on the data is visualized.

## Files in this Repository

- **`lfw_pca_face_recognition.ipynb`**: The main Jupyter notebook where the **LFW dataset** is loaded, PCA is applied, and the features are visualized.

## Features

- **LFW Dataset**: A dataset of labeled faces in various environments, used for face recognition tasks.
- **PCA for Dimensionality Reduction**: Apply PCA to reduce the dimensionality of image data while retaining key features.
- **Face Recognition**: The notebook lays the groundwork for more advanced face recognition or classification tasks using PCA.
- **Visualization**: Visualizes both the original images and their transformed versions after PCA.

## Requirements

To run this notebook, you will need the following Python libraries:
- **NumPy**
- **Pandas**
- **Scikit-learn**
- **Matplotlib**

You can install them using `pip`:

```bash
pip install numpy pandas scikit-learn matplotlib
