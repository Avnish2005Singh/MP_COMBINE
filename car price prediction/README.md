# 🚗 Car Price Prediction System

**Name:** Avnish Singh

**Registration Number:** 23BCE11090

**Application Number:** IN26011337

**Batch Number:** 1A

**Email ID:** avnish.23bce11090@vitbhopal.ac.in

A machine learning project that predicts the **selling price of used cars** using a **Random Forest Regressor**.

---

# 📋 Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Project Workflow](#project-workflow)
- [Model Details](#model-details)
- [Results](#results)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Author](#author)

---

# 🔍 Overview

Buying or selling a used car often involves uncertainty in determining a fair market price. This project develops a **Random Forest Regression** model that predicts the selling price of a used car using features such as present price, kilometers driven, fuel type, transmission, seller type, ownership history, and car age. The trained model is saved using **Pickle** for future use and can be integrated into a Flask application if required.

---

# 📊 Dataset

| Property | Detail |
|----------|--------|
| **Source** | https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho |
| **File Used** | `car data.csv` |
| **Records** | ~301 |
| **Target Variable** | `Selling_Price` (₹ Lakhs) |

## Features

| Feature | Type | Description |
|----------|------|-------------|
| `Present_Price` | Numeric | Current ex-showroom price of the car |
| `Kms_Driven` | Numeric | Total kilometers driven |
| `Fuel_Type` | Categorical | Petrol, Diesel, CNG |
| `Seller_Type` | Categorical | Dealer or Individual |
| `Transmission` | Categorical | Manual or Automatic |
| `Owner` | Numeric | Number of previous owners |
| `Car_Age` | Engineered | Age of the car calculated from manufacturing year |

> **Dropped Columns:** `Car_Name` and `Year` (replaced with `Car_Age`).

---

# 🛠️ Project Workflow

```text
1. Environment Setup
   └── Install required Python libraries

2. Dataset Acquisition
   └── Download CarDekho dataset using OpenDatasets

3. Exploratory Data Analysis
   ├── Inspect dataset shape
   ├── Check missing values
   ├── Analyze feature distributions
   └── Understand relationships between variables

4. Data Cleaning & Feature Engineering
   ├── Create Car_Age feature
   ├── Remove unnecessary columns
   ├── Encode categorical variables
   └── Prepare dataset for training

5. Model Training
   ├── Split data into training and testing sets
   └── Train RandomForestRegressor

6. Model Evaluation
   ├── Calculate R² Score
   └── Calculate RMSE

7. Model Serialization
   └── Save trained model using Pickle
```

---

# 🤖 Model Details

| Parameter | Value |
|-----------|-------|
| **Algorithm** | Random Forest Regressor |
| **n_estimators** | 100 |
| **random_state** | 42 |
| **Train/Test Split** | 80:20 |
| **Serialization** | Pickle (`.pkl`) |

## Why Random Forest?

- Handles non-linear relationships effectively.
- Resistant to overfitting compared to a single decision tree.
- Works well with tabular datasets.
- Produces accurate predictions with minimal feature engineering.

---

# 📈 Results

The model performance is evaluated using:

| Metric | Description |
|--------|-------------|
| **R² Score** | Measures how well the model explains the variance in selling price |
| **RMSE** | Root Mean Squared Error indicating average prediction error |

> Detailed performance metrics are available in the Jupyter Notebook.

---

# 🧰 Tech Stack

| Tool / Library | Purpose |
|---------------|---------|
| Python 3 | Programming Language |
| Pandas | Data Analysis |
| NumPy | Numerical Computing |
| Scikit-learn | Machine Learning |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Pickle | Model Serialization |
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

# Open the project directory
cd "car price prediction"

# Install dependencies
pip install pandas numpy scikit-learn matplotlib seaborn opendatasets

# Launch Jupyter Notebook
jupyter notebook "CAR_PRICE_PREDICTOR.ipynb"
```

> **Note:** The dataset is downloaded automatically using **OpenDatasets**. During the first execution, you will be prompted to enter your Kaggle username and API key.

---

# 📁 Project Structure

```text
car price prediction/
│
├── CAR_PRICE_PREDICTOR.ipynb
├── car_price_model.pkl
├── vehicle-dataset-from-cardekho/
│   ├── car data.csv
│   ├── CAR DETAILS FROM CAR DEKHO.csv
│   ├── Car details v3.csv
│   └── car details v4.csv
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

### Built using Python & Scikit-learn

</div>
