# Practical Lab 3: Dogs vs Cats Classification

**Student Name:** Ricardo Mohammed  
**Student ID:** 7500382  
**Date:** November 28th, 2026

## Overview

In this lab, we will:

1. Prepare the Dogs vs Cats dataset (5,000 images)
2. Perform Exploratory Data Analysis (EDA)
3. Train a custom CNN from scratch
4. Fine-tune a pre-trained VGG16 model (transfer learning)
5. Compare model performance using multiple metrics
6. Draw conclusions and recommendations

**GitHub Repository:** https://github.com/ricardo-mohammed/cnn-lab.git

> **Instructor:** The lab solution is [CNN_DogsCats_Lab3.ipynb](notebooks/CNN_DogsCats_Lab3.ipynb).

## Lab Summary

This lab uses a 5,000-image subset of the Kaggle Dogs vs. Cats dataset to explore image classification with convolutional neural networks. It covers data preparation and exploratory analysis, trains a custom CNN with augmentation and dropout, fine-tunes a pre-trained VGG16 model, and compares their performance on held-out test data.

## Talking Points

1. **Data preparation and EDA:** The images are varied in lighting, background, and orientation, and the classes are balanced. Occlusion, unusual cropping, and similar backgrounds make robust feature learning important.
2. **Custom CNN and regularization:** A three-block CNN increases filters from 32 to 64 to 128. Random flips, rotations, zoom, and 0.5 dropout help reduce overfitting on the relatively small dataset.
3. **Transfer learning and fine-tuning:** VGG16's pre-trained ImageNet features are first frozen while training a new classifier head; the upper convolutional layers are then fine-tuned with a low learning rate.
4. **Overfitting and callbacks:** Comparing training and validation curves helps identify overfitting. ModelCheckpoint preserves the weights from the epoch with the lowest validation loss.
5. **Evaluation and error analysis:** Confusion matrices, precision-recall curves, and visual inspection of misclassified images reveal model biases and cases where predictions fail.

## Installation

Use Python 3.12 to create and activate a virtual environment, then install the project dependencies.

### Windows PowerShell

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### macOS or Linux

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Open `notebooks/CNN_DogsCats_Lab3.ipynb` in Jupyter or VS Code and select the virtual environment as the notebook kernel.
