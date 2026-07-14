# White Blood Cell Classification with Machine Learning and CNNs

This repository contains an academic project focused on the classification of white blood cells from microscopy images. The work compares a classical Computer Vision pipeline with a modern deep learning approach based on Convolutional Neural Networks and transfer learning.

## Project Overview

The goal is to classify individual white blood cell images into 13 classes using image-based features and deep learning models. The project addresses several challenges typical of medical imaging:

- strong class imbalance
- visual similarity between classes
- variability in image quality and staining
- small differences between morphologically similar cells

## Objectives

- build a reliable image classification pipeline for white blood cells
- compare classical feature-based methods with CNN-based approaches
- evaluate performance using macro F1-score, which is more appropriate than accuracy for imbalanced datasets
- provide reproducible notebooks for experimentation and model training

## Dataset

The project uses a local dataset folder named `IMA205-challenge` placed at the project root. Expected files include:

- `IMA205-challenge/train_metadata.csv`
- `IMA205-challenge/test_metadata.csv`
- `IMA205-challenge/train/`
- `IMA205-challenge/test/`

## Methodology

### 1. Classical Machine Learning Approach

The first notebook explores a traditional pipeline based on:

- image segmentation
- geometric feature extraction
- feature engineering
- SVM classification with hyperparameter tuning

This part helps illustrate the limitations of manually designed features on noisy medical images.

### 2. Deep Learning Approach

The second notebook focuses on a CNN-based workflow using:

- transfer learning
- image augmentation
- weighted sampling to handle class imbalance
- focal loss
- cross-validation
- test-time augmentation
- ensemble prediction

## Repository Structure

- `Classical_methods.ipynb` — classical Computer Vision + machine learning workflow
- `CNN_methods.ipynb` — deep learning workflow with CNNs
- `IMA205-challenge/` — dataset directory
- `projet_IM05.tex` — LaTeX report source
- `rapport_IM05_fr.pdf` — French report PDF
- `report_IM05_eng.pdf` — English report PDF

## Environment Setup

This project was developed with Python. A typical setup is:

```bash
pip install pandas numpy matplotlib scikit-image scikit-learn joblib tqdm pillow torch torchvision albumentations timm seaborn
```

If you are using Jupyter Notebook or Jupyter Lab, launch it from the project root and open the notebooks directly.

## How to Run

1. Place the dataset folder `IMA205-challenge` at the root of this repository.
2. Open the notebook you want to use:
   - `Classical_methods.ipynb` for the classical pipeline
   - `CNN_methods.ipynb` for the deep learning pipeline
3. Run the cells in order.

The notebooks are designed to read the dataset from the project root using relative paths.

## Notes

- Macro F1-score is the primary evaluation metric because the dataset is highly imbalanced.
- The deep learning workflow is intended to be more robust than the feature-engineering approach on difficult medical images.
- The project also includes a report in both French and English for additional context.

## License

This project is intended for academic and educational use.
