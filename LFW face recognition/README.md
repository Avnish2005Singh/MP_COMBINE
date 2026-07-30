# 👤 Face Recognition using CNN — Labeled Faces in the Wild (LFW)

**Name:** Avnish Singh

**Registration Number:** 23BCE11090

**Application Number:** IN26011337

**Batch Number:** 1A

**Email ID:** avnish.23bce11090@vitbhopal.ac.in

A deep learning project that recognizes **faces of 7 public figures** from the **Labeled Faces in the Wild (LFW)** dataset using a custom **Convolutional Neural Network (CNN)** built with TensorFlow/Keras, targeting **90%+ accuracy**.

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

Face recognition is one of the most important applications of computer vision, widely used in security systems, authentication, surveillance, and digital photo management. This project uses the **Labeled Faces in the Wild (LFW)** benchmark dataset to train a custom **Convolutional Neural Network (CNN)** capable of recognizing seven public figures. The model employs **Batch Normalization, Dropout, Data Augmentation, and Learning Rate Scheduling** to improve classification performance.

---

# 📊 Dataset

| Property | Detail |
|----------|--------|
| **Source** | http://vis-www.cs.umass.edu/lfw/ |
| **Dataset Loader** | `sklearn.datasets.fetch_lfw_people` |
| **Total Images** | 1,288 |
| **Image Size** | 50 × 37 Pixels (Grayscale) |
| **Minimum Images per Person** | 70 |
| **Classes** | 7 Individuals |
| **Train/Test Split** | 80:20 (Stratified) |

## Individuals Included

| Person | Description |
|----------|-------------|
| Ariel Sharon | Former Prime Minister of Israel |
| Colin Powell | Former U.S. Secretary of State |
| Donald Rumsfeld | Former U.S. Secretary of Defense |
| George W. Bush | 43rd President of the United States |
| Gerhard Schröder | Former Chancellor of Germany |
| Hugo Chávez | Former President of Venezuela |
| Tony Blair | Former Prime Minister of the United Kingdom |

> **Note:** The dataset is imbalanced, with George W. Bush having the highest number of images.

---

# 🛠️ Project Workflow

```text
1. Environment Setup
   └── Install TensorFlow, NumPy, Matplotlib, Scikit-learn and Seaborn

2. Dataset Loading
   └── Load the LFW dataset using sklearn.datasets.fetch_lfw_people

3. Data Exploration
   ├── Inspect dataset dimensions
   ├── Check class distribution
   └── Visualize sample face images

4. Data Preprocessing
   ├── Reshape images for CNN input
   ├── Normalize pixel values
   ├── Apply data augmentation
   └── Split dataset into training and testing sets

5. Model Building
   └── Design a CNN with Batch Normalization and Dropout

6. Model Training
   ├── Train using Adam optimizer
   ├── Apply ReduceLROnPlateau
   └── Apply EarlyStopping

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
| **Block 1** | Conv2D → BatchNorm → MaxPooling → Dropout | 32 | Low-level feature extraction |
| **Block 2** | Conv2D → BatchNorm → MaxPooling → Dropout | 64 | Intermediate feature extraction |
| **Block 3** | Conv2D → BatchNorm → MaxPooling → Dropout | 128 | High-level feature extraction |
| **Output Head** | Flatten → Dense → Dropout → Softmax | — | 7-Class Face Classification |

## Training Configuration

| Parameter | Value |
|-----------|-------|
| **Input Shape** | 50 × 37 × 1 |
| **Optimizer** | Adam |
| **Loss Function** | Sparse Categorical Cross-Entropy |
| **Learning Rate Scheduler** | ReduceLROnPlateau |
| **Early Stopping** | Patience = 20 |
| **Data Augmentation** | Rotation, Shift, Horizontal Flip, Zoom |

---

# 📈 Results

The CNN model is evaluated using the following performance metrics:

| Metric | Description |
|--------|-------------|
| **Test Accuracy** | Overall classification accuracy |
| **Test Loss** | Sparse categorical cross-entropy loss |
| **Precision** | Per-class prediction accuracy |
| **Recall** | Ability to correctly identify each individual |
| **F1-Score** | Balance between Precision and Recall |
| **Confusion Matrix** | Visualization of predicted vs actual identities |

## Additional Visualizations

- 📈 Training Accuracy vs Validation Accuracy
- 📉 Training Loss vs Validation Loss
- 🖼️ Predicted vs Actual Face Recognition Results
- 📊 Confusion Matrix Heatmap

> Complete evaluation results and visualizations are available in the Jupyter Notebook.

---

# 🧰 Tech Stack

| Tool / Library | Purpose |
|---------------|---------|
| Python 3 | Programming Language |
| TensorFlow / Keras | Deep Learning Framework |
| Scikit-learn | Dataset Loading, Model Evaluation |
| NumPy | Numerical Computing |
| Matplotlib | Data Visualization |
| Seaborn | Confusion Matrix Visualization |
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
cd "LFW face recognition"

# Install required packages
pip install tensorflow matplotlib numpy scipy scikit-learn seaborn

# Launch Jupyter Notebook
jupyter notebook "LFW.ipynb"
```

> **Note:** The LFW dataset is downloaded automatically by **scikit-learn** during the first execution. No Kaggle account is required.

---

# 📁 Project Structure

```text
LFW face recognition/
│
├── LFW.ipynb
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
