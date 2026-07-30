# 🧠 Brain Tumor Classification using CNN — MRI Images

**Name:** Avnish Singh

**Registration Number:** 23BCE11090

**Application Number:** IN26011337

**Batch Number:** 1A

**Email ID:** avnish.23bce11090@vitbhopal.ac.in

A deep learning project that classifies brain MRI scans into **4 categories** — Glioma, Meningioma, No Tumor, and Pituitary — using a custom **Convolutional Neural Network (CNN)** built with TensorFlow/Keras, targeting **90%+ accuracy**.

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

Brain tumors are one of the most critical conditions requiring early and accurate diagnosis. This project leverages **deep learning** to automatically classify brain MRI images into four categories: **Glioma, Meningioma, No Tumor, and Pituitary**. A custom CNN architecture with data augmentation, batch normalization, dropout, and learning-rate scheduling is used to achieve high classification accuracy on unseen MRI images.

---

# 📊 Dataset

| Property | Detail |
|----------|--------|
| **Source** | https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset |
| **Training Images** | ~5,600 |
| **Testing Images** | ~1,600 |
| **Image Type** | Grayscale MRI Scans |
| **Input Size** | 64 × 64 Pixels |
| **Classes** | 4 |

## Classes

| Class | Description |
|--------|-------------|
| **Glioma** | Tumor arising from glial cells |
| **Meningioma** | Tumor arising from the meninges |
| **No Tumor** | Healthy brain MRI |
| **Pituitary** | Tumor in the pituitary gland |

---

# 🛠️ Project Workflow

```text
1. Environment Setup
   └── Install TensorFlow, NumPy, Matplotlib, Scikit-learn, Seaborn

2. Dataset Acquisition
   └── Download Brain Tumor MRI Dataset using OpenDatasets

3. Data Exploration
   ├── Inspect folder structure
   ├── Count images per class
   └── Display sample MRI images

4. Data Preprocessing
   ├── Resize images to 64×64
   ├── Normalize pixel values
   ├── Apply data augmentation
   └── Prepare training and testing datasets

5. Model Building
   └── Construct a CNN with Batch Normalization, Dropout and Global Average Pooling

6. Model Training
   ├── Train up to 40 epochs
   ├── ReduceLROnPlateau
   └── EarlyStopping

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
| **Block 1** | Conv2D → Conv2D → BatchNorm → MaxPool → Dropout | 32 | Feature extraction |
| **Block 2** | Conv2D → Conv2D → BatchNorm → MaxPool → Dropout | 64 | Deeper feature extraction |
| **Block 3** | Conv2D → Conv2D → BatchNorm → MaxPool → Dropout | 128 | High-level feature extraction |
| **Output Head** | GlobalAveragePooling2D → Dense → Softmax | — | Multi-class classification |

## Training Configuration

| Parameter | Value |
|-----------|-------|
| **Input Shape** | 64 × 64 × 1 |
| **Optimizer** | Adam |
| **Loss Function** | Categorical Cross-Entropy |
| **Maximum Epochs** | 40 |
| **Learning Rate Scheduler** | ReduceLROnPlateau |
| **Early Stopping** | Patience = 12 |

---

# 📈 Results

The CNN model is evaluated using the following performance metrics:

| Metric | Description |
|--------|-------------|
| **Test Accuracy** | Overall prediction accuracy |
| **Test Loss** | Cross-entropy loss |
| **Precision** | Positive prediction accuracy |
| **Recall** | Ability to detect positive samples |
| **F1-Score** | Balance between Precision and Recall |
| **Confusion Matrix** | Visualization of predicted vs actual classes |

### Additional Visualizations

- 📈 Training Accuracy vs Validation Accuracy
- 📉 Training Loss vs Validation Loss
- 🖼️ Predicted vs Actual MRI Images
- 📊 Confusion Matrix Heatmap

> Complete results and visualizations are available in the Jupyter Notebook.

---

# 🧰 Tech Stack

| Tool / Library | Purpose |
|---------------|---------|
| Python 3 | Programming Language |
| TensorFlow / Keras | Deep Learning Framework |
| NumPy | Numerical Computing |
| Matplotlib | Data Visualization |
| Seaborn | Confusion Matrix Visualization |
| Scikit-learn | Evaluation Metrics |
| Pillow (PIL) | Image Processing |
| OpenDatasets | Dataset Download |
| Jupyter Notebook | Development Environment |

---

# 🚀 Getting Started

## Prerequisites

- Python 3.8 or later
- pip or conda
- Kaggle account

## Installation

```bash
# Clone the repository
git clone <repository-url>

# Enter the project directory
cd "Cancer Classification"

# Install required packages
pip install tensorflow matplotlib numpy scipy scikit-learn seaborn opendatasets

# Launch Jupyter Notebook
jupyter notebook "Cancer Classification.ipynb"
```

> **Note:** The notebook downloads the dataset automatically using **OpenDatasets**. During the first execution, provide your Kaggle username and API key when prompted.

---

# 📁 Project Structure

```text
Cancer Classification/
│
├── Cancer Classification.ipynb
├── README.md
└── brain-tumor-mri-dataset/
    ├── Training/
    │   ├── glioma/
    │   ├── meningioma/
    │   ├── notumor/
    │   └── pituitary/
    └── Testing/
        ├── glioma/
        ├── meningioma/
        ├── notumor/
        └── pituitary/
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
