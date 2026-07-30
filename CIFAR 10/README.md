# 🖼️ CIFAR-10 Image Classification using CNN

**Name:** Avnish Singh

**Registration Number:** 23BCE11090

**Application Number:** IN26011337

**Batch Number:** 1A

**Email ID:** avnish.23bce11090@vitbhopal.ac.in

A deep learning project that classifies **32×32 RGB images** into **10 categories** using a custom **Convolutional Neural Network (CNN)** built with TensorFlow/Keras, targeting **85%+ accuracy**.

---

# 📋 Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Project Workflow](#project-workflow)
- [Model Architecture](#model-architecture)
- [Results](#results)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Author](#author)

---

# 🔍 Overview

CIFAR-10 is one of the most widely used benchmark datasets in computer vision. This project develops a custom **Convolutional Neural Network (CNN)** with **Batch Normalization, Dropout, and Data Augmentation** to classify color images into ten real-world object categories. The model is trained using TensorFlow/Keras and evaluated using multiple performance metrics and visualizations.

---

# 📊 Dataset

| Property | Detail |
|----------|--------|
| **Source** | https://www.cs.toronto.edu/~kriz/cifar.html |
| **Training Images** | 50,000 |
| **Test Images** | 10,000 |
| **Image Size** | 32 × 32 × 3 (RGB) |
| **Classes** | 10 |

## Classes

| Class ID | Category | Class ID | Category |
|----------|----------|----------|----------|
| 0 | Airplane | 5 | Dog |
| 1 | Automobile | 6 | Frog |
| 2 | Bird | 7 | Horse |
| 3 | Cat | 8 | Ship |
| 4 | Deer | 9 | Truck |

---

# 🛠️ Project Workflow

```text
1. Environment Setup
   └── Install TensorFlow, NumPy, Matplotlib, Scikit-learn and Seaborn

2. Dataset Loading
   └── Load CIFAR-10 dataset directly using tf.keras.datasets

3. Data Exploration
   ├── Visualize sample images
   └── Verify dataset dimensions and class distribution

4. Data Preprocessing
   ├── Normalize pixel values
   ├── Apply data augmentation
   └── Prepare training and testing datasets

5. Model Building
   └── Design a 3-block CNN with Batch Normalization and Dropout

6. Model Training
   ├── Train for 30 epochs
   ├── Apply learning rate scheduling
   └── Monitor validation performance

7. Model Evaluation
   ├── Test Accuracy
   ├── Test Loss
   ├── Classification Report
   ├── Confusion Matrix
   └── Prediction Visualization
```

---

# 🏗️ Model Architecture

A custom **Sequential CNN** consisting of three convolutional blocks.

| Block | Layers | Filters | Description |
|--------|---------|---------|-------------|
| **Block 1** | Conv2D → Conv2D → BatchNorm → MaxPooling → Dropout | 32 | Low-level feature extraction |
| **Block 2** | Conv2D → Conv2D → BatchNorm → MaxPooling → Dropout | 64 | Intermediate feature extraction |
| **Block 3** | Conv2D → Conv2D → BatchNorm → MaxPooling → Dropout | 128 | High-level feature extraction |
| **Output Head** | Flatten → Dense → Softmax | — | 10-class classification |

## Training Configuration

| Parameter | Value |
|-----------|-------|
| **Input Shape** | 32 × 32 × 3 |
| **Optimizer** | Adam |
| **Loss Function** | Sparse Categorical Cross-Entropy |
| **Batch Size** | 64 |
| **Maximum Epochs** | 30 |
| **Learning Rate Scheduler** | ReduceLROnPlateau |
| **Data Augmentation** | Rotation, Shift, Horizontal Flip |

---

# 📈 Results

The trained CNN model is evaluated using the following metrics:

| Metric | Description |
|--------|-------------|
| **Test Accuracy** | Overall classification accuracy |
| **Test Loss** | Sparse categorical cross-entropy loss |
| **Precision** | Per-class prediction accuracy |
| **Recall** | Ability to identify correct class samples |
| **F1-Score** | Harmonic mean of Precision and Recall |
| **Confusion Matrix** | Predicted vs Actual class visualization |

### Additional Visualizations

- 📈 Training Accuracy vs Validation Accuracy
- 📉 Training Loss vs Validation Loss
- 🖼️ Predicted vs Actual Image Classification
- 📊 Confusion Matrix Heatmap

> Detailed training curves, classification report, and confusion matrix are available in the Jupyter Notebook.

---

# 🧰 Tech Stack

| Tool / Library | Purpose |
|---------------|---------|
| Python 3 | Programming Language |
| TensorFlow / Keras | Deep Learning Framework |
| NumPy | Numerical Computing |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-learn | Model Evaluation |
| Jupyter Notebook | Development Environment |

---

# 🚀 Getting Started

## Prerequisites

- Python 3.8 or later
- pip or conda

## Installation

```bash
# Clone the repository
git clone <repository-url>

# Open the project directory
cd "CIFAR 10"

# Install required packages
pip install tensorflow matplotlib numpy scipy scikit-learn seaborn

# Launch Jupyter Notebook
jupyter notebook "CIFAR-10.ipynb"
```

> **Note:** The CIFAR-10 dataset is automatically downloaded by TensorFlow during the first execution. No Kaggle account is required.

---

# 📁 Project Structure

```text
CIFAR 10/
│
├── CIFAR-10.ipynb
└── README.md
```

---

# 👤 Author

| Field | Detail |
|--------|--------|
| **Name** | Avnish Singh |
| **Registration Number** | 23BCE11090 |
| **Application Number** | IN26011337 |
| **Batch Number** | 1A |
| **Email** | avnish.23bce11090@vitbhopal.ac.in |

---

<div align="center">

### Built using Python & TensorFlow

</div>
