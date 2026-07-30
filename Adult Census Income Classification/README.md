# 💰 Adult Census Income Classification

**Name:** Avnish Singh

**Registration Number:** 23BCE11090

**Application Number:** IN26011337

**Batch Number:** 1A

**Email ID:** avnish.23bce11090@vitbhopal.ac.in

A machine learning project that predicts whether an individual's annual income exceeds **$50K** based on demographic and employment features from the **Adult Census Income Dataset** (Kaggle).

---

# 📋 Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Project Workflow](#project-workflow)
- [Models Used](#models-used)
- [Results](#results)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Author](#author)

---

# 🔍 Overview

Income inequality analysis is a well-known problem in socio-economic research. This project builds and compares **five classical supervised learning classifiers** to predict whether a person earns more than **$50K per year** using census data. The complete pipeline includes data loading, preprocessing, feature engineering, model training, and performance evaluation.

---

# 📊 Dataset

| Property | Detail |
|----------|--------|
| **Source** | https://www.kaggle.com/datasets/priyamchoksi/adult-census-income-dataset |
| **Records** | ~32,561 |
| **Features** | 14 demographic and employment-related attributes |
| **Target Variable** | `income` (`>50K` / `<=50K`) |

## Key Features

| Feature | Type | Description |
|---------|------|-------------|
| `age` | Numeric | Age of the individual |
| `workclass` | Categorical | Employment type |
| `education` | Categorical | Highest education level |
| `education.num` | Numeric | Numeric education level |
| `marital.status` | Categorical | Marital status |
| `occupation` | Categorical | Occupation type |
| `relationship` | Categorical | Family relationship |
| `race` | Categorical | Ethnicity |
| `sex` | Categorical | Gender |
| `capital.gain` | Numeric | Capital gain |
| `capital.loss` | Numeric | Capital loss |
| `hours.per.week` | Numeric | Weekly working hours |
| `native.country` | Categorical | Country of origin |

---

# 🛠️ Project Workflow

```text
1. Dataset Understanding
   └── Load dataset and inspect its structure

2. Data Cleaning
   ├── Remove leading/trailing spaces
   ├── Replace '?' with NaN
   ├── Fill missing values
   └── Remove duplicate records

3. Feature Engineering
   ├── Encode target variable
   ├── One-hot encode categorical features
   ├── Split data into training and testing sets
   └── Apply StandardScaler

4. Model Building
   ├── Logistic Regression
   ├── Decision Tree
   ├── Random Forest
   ├── K-Nearest Neighbors
   └── Support Vector Machine

5. Performance Evaluation
   ├── Accuracy
   ├── Precision
   ├── Recall
   ├── F1-Score
   └── ROC-AUC
```

---

# 🤖 Models Used

| Model | Description |
|--------|-------------|
| **Logistic Regression** | Linear classifier for binary prediction |
| **Decision Tree** | Tree-based classification algorithm |
| **Random Forest** | Ensemble of multiple decision trees |
| **K-Nearest Neighbors (KNN)** | Distance-based classification algorithm |
| **Support Vector Machine (SVM)** | Margin-based classifier |

---

# 📈 Results

The trained models are evaluated using the following performance metrics:

| Metric | Description |
|--------|-------------|
| **Accuracy** | Overall prediction accuracy |
| **Precision** | Correct positive predictions |
| **Recall** | Ability to identify positive samples |
| **F1-Score** | Balance between Precision and Recall |
| **ROC-AUC** | Area under the ROC Curve |

> Detailed comparison of all models is available in the Jupyter Notebook.

---

# 🧰 Tech Stack

| Tool / Library | Purpose |
|---------------|---------|
| Python 3 | Programming Language |
| Pandas | Data manipulation |
| NumPy | Numerical computation |
| Scikit-learn | Machine learning algorithms |
| KaggleHub | Dataset download |
| Jupyter Notebook | Development environment |

---

# 🚀 Getting Started

## Prerequisites

- Python 3.8 or above
- pip or conda
- Kaggle account
- Kaggle API configured

## Installation

```bash
# Clone the repository
git clone <repository-url>

# Open the project directory
cd "Adult Census Income Classification"

# Install dependencies
pip install numpy pandas scikit-learn kagglehub jupyter

# Start Jupyter Notebook
jupyter notebook "Assignment.ipynb"
```

> **Note:** Ensure your `kaggle.json` API credentials are configured before running the notebook.

---

# 📁 Project Structure

```text
Adult Census Income Classification/
│
├── Assignment.ipynb
├── README.md
└── anaconda_projects/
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

### Built using Python & Scikit-learn

</div>
