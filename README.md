# Multible_classification_for_dryBean
Deep Learning multi-class classification project using PyTorch to classify dry bean varieties. Includes EDA, feature importance analysis, data preprocessing, BatchNorm, AdamW, learning rate scheduling, early stopping, and model evaluation.

# Dry Bean Multi-Class Classification using PyTorch

## Overview

This project implements a Deep Neural Network (DNN) using PyTorch to classify dry bean varieties into seven different classes based on their morphological characteristics.

The objective of this project is to build an end-to-end machine learning pipeline that covers data exploration, preprocessing, model development, optimization, and evaluation using modern deep learning techniques.

---

## Dataset

The project uses the **Dry Bean Dataset**, which contains 13,611 samples and 16 numerical features extracted from bean images.

### Classes

* BARBUNYA
* BOMBAY
* CALI
* DERMASON
* HOROZ
* SEKER
* SIRA

### Features

* Area
* Perimeter
* MajorAxisLength
* MinorAxisLength
* AspectRatio
* Eccentricity
* ConvexArea
* EquivDiameter
* Extent
* Solidity
* Roundness
* Compactness
* ShapeFactor1
* ShapeFactor2
* ShapeFactor3
* ShapeFactor4

---

## Project Pipeline

### 1. Exploratory Data Analysis (EDA)

* Dataset inspection
* Statistical summary
* Class distribution analysis
* Correlation heatmap
* Feature relationship investigation

### 2. Feature Importance Analysis

Feature importance was evaluated using a Random Forest model to better understand which features contribute most to bean classification.

Top important features included:

* Compactness
* Perimeter
* ShapeFactor3
* ShapeFactor1
* MajorAxisLength

---

## Data Preprocessing

The following preprocessing steps were applied:

* Label Encoding for target classes
* Train / Validation / Test split
* Feature scaling using StandardScaler
* Conversion to PyTorch tensors
* TensorDataset and DataLoader creation

Dataset Split:

* Training Set: 80%
* Validation Set: 10%
* Test Set: 10%

---

## Model Architecture

Neural Network Architecture:

16 → 64 → 128 → 64 → 32 → 7

Detailed Structure:

* Linear(16, 64)

* BatchNorm1d(64)

* ReLU

* Linear(64, 128)

* BatchNorm1d(128)

* ReLU

* Linear(128, 64)

* BatchNorm1d(64)

* ReLU

* Linear(64, 32)

* BatchNorm1d(32)

* ReLU

* Linear(32, 7)

Output Layer:

* 7 neurons representing the seven bean classes

---

## Training Configuration

### Loss Function

* CrossEntropyLoss

### Optimizer

* AdamW

### Weight Initialization

* Kaiming (He) Initialization

### Regularization

* Weight Decay

### Learning Rate Scheduler

* ReduceLROnPlateau

### Early Stopping

* Implemented to prevent overfitting and stop training when validation performance stops improving.

---

## Evaluation Metrics

The model was evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix
* Classification Report

---

## Results

### Best Validation Accuracy

**94.24%**

### Test Accuracy

**92%**

### Classification Performance

The model achieved strong performance across most classes, with the primary confusion occurring between:

* DERMASON
* SIRA

which have very similar morphological characteristics.

---

## Technologies Used

* Python
* PyTorch
* Scikit-Learn
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## Machine Learning Concepts Demonstrated

* Multi-Class Classification
* Data Preprocessing
* Feature Importance Analysis
* Feature Scaling
* Neural Network Design
* Batch Normalization
* Weight Initialization
* AdamW Optimization
* Learning Rate Scheduling
* Early Stopping
* Model Evaluation
* Hyperparameter Tuning

---

## Future Improvements

* Experiment with Focal Loss
* Perform additional feature engineering
* Apply class balancing techniques
* Compare with XGBoost and LightGBM
* Explore ensemble approaches

---

## Author

**Muath AL Biryaa**

Artificial Intelligence & Data Science Enthusiast
PyTorch | Machine Learning | Deep Learning
