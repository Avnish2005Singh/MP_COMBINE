# 🎬 Movie Recommendation System

**Name:** Avnish Singh

**Registration Number:** 23BCE11090

**Application Number:** IN26011337

**Batch Number:** 1A

**Email ID:** avnish.23bce11090@vitbhopal.ac.in

A web-based **Movie Recommendation System** built using **Python**, **Flask**, **Pandas**, and **Scikit-learn**. The application recommends similar movies based on genre similarity using **TF-IDF Vectorization** and **Cosine Similarity**.

---

# 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Running the Application](#running-the-application)
- [Recommendation Algorithm](#recommendation-algorithm)
- [Dataset](#dataset)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

# 📌 Overview

The **Movie Recommendation System** helps users discover movies similar to their selected movie using a **Content-Based Filtering** approach. It analyzes movie genres by converting them into numerical vectors using **TF-IDF Vectorization** and computes similarity scores using **Cosine Similarity**.

The project provides a simple and user-friendly web interface built with **Flask**, allowing users to receive movie recommendations instantly.

---

# 🚀 Features

- 🎥 Content-based movie recommendations
- 🔍 Fast recommendation generation
- 🌐 User-friendly Flask web interface
- 📊 TF-IDF Vectorization
- 📈 Cosine Similarity-based recommendations
- 🖥️ Simple and responsive UI
- ⚡ Lightweight and easy to run locally

---

# 🛠️ Tech Stack

| Tool / Library | Purpose |
|---------------|---------|
| **Python 3** | Programming Language |
| **Flask** | Backend Web Framework |
| **Pandas** | Data Processing |
| **NumPy** | Numerical Computing |
| **Scikit-learn** | TF-IDF & Cosine Similarity |
| **HTML5** | Frontend Structure |
| **CSS3** | Styling |

---

# 📂 Project Structure

```text
Movie-Recommendation-System/
│
├── app.py
├── recommender.py
├── movies.csv
├── requirements.txt
├── README.md
├── templates/
│   └── index.html
└── static/
    └── style.css
```

---

# ⚙️ Installation

## Clone the Repository

```bash
git clone <repository-url>
```

## Navigate to the Project Folder

```bash
cd Movie-Recommendation-System
```

## Create a Virtual Environment

```bash
python -m venv venv
```

## Activate the Virtual Environment

### Windows

```bash
venv\Scripts\activate
```

### Linux/macOS

```bash
source venv/bin/activate
```

## Install Required Packages

```bash
pip install -r requirements.txt
```

---


# 🧠 Recommendation Algorithm

The system uses **Content-Based Filtering**.

## Workflow

1. Load the movie dataset.
2. Extract movie genres.
3. Convert genres into TF-IDF vectors.
4. Compute cosine similarity between all movies.
5. Recommend the five most similar movies.

---

# 📊 Dataset

| Property | Detail |
|----------|--------|
| **Dataset** | MovieLens Latest Small Dataset |
| **Source** | GroupLens Research |
| **Contains** | Movie Titles, Genres, Ratings |

---

# 📈 Future Improvements

- 🎬 Movie posters
- 🔍 Search autocomplete
- 🌐 TMDb API integration
- 👤 User authentication
- 🤖 Personalized recommendations
- ⭐ Rating prediction
- 📱 Fully responsive UI
- 🌙 Dark mode support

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

### 🎬 Built using Python, Flask & Scikit-learn

</div>
