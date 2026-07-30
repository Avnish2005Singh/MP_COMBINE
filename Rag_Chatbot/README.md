# 📄 Amazon Quarterly Report RAG Chatbot

**Author:** Avnish Singh

**Registration Number:** 23BCE11090

**Application Number:** IN26011337

**Batch Number:** 1A

**Email ID:** avnish.23bce11090@vitbhopal.ac.in

A **Retrieval-Augmented Generation (RAG)** chatbot that answers questions about Amazon's quarterly (10-Q) report using the actual filing text. The chatbot retrieves the most relevant report sections through **vector similarity search** and generates grounded responses with source citations using **Google Gemini**.

**Tech Stack:** FastAPI · Sentence Transformers · FAISS · Google Gemini · HTML · CSS · JavaScript

---

# 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Installation](#installation)
- [Running the Application](#running-the-application)
- [Using Your Own Documents](#using-your-own-documents)
- [API Reference](#api-reference)
- [Customization](#customization)
- [Disclaimer](#disclaimer)
- [Author](#author)

---

# 📌 Overview

This project implements a **Retrieval-Augmented Generation (RAG)** pipeline for answering questions about Amazon's quarterly financial reports.

Instead of relying only on a Large Language Model (LLM), the chatbot first retrieves the most relevant report excerpts using **Sentence Transformers** and **FAISS**. These retrieved passages are then provided as context to **Google Gemini**, enabling accurate, grounded, and source-backed responses.

---

# 🏗️ Architecture

```text
User Question
      │
      ▼
Sentence Transformer Embedding
      │
      ▼
FAISS Vector Search
      │
      ▼
Top-K Relevant Report Chunks
      │
      ▼
Google Gemini
      │
      ▼
Grounded Answer + Source Citations
```

---

# 📂 Project Structure

```text
amazon-rag-chatbot/
│
├── app/
│   ├── config.py
│   ├── ingest.py
│   ├── rag.py
│   └── main.py
│
├── static/
│
├── data/
│   ├── source/
│   └── index/
│
├── requirements.txt
├── .env.example
└── README.md
```

---

# ✨ Features

- 📄 Retrieval-Augmented Generation (RAG)
- 🔍 Semantic document search using FAISS
- 🤖 Google Gemini for answer generation
- 📚 Source citations included with every answer
- ⚡ FastAPI backend
- 💬 Interactive chat interface
- 📑 Automatic PDF parsing and indexing
- 🔄 Re-indexing support for new documents

---

# 🛠️ Tech Stack

| Tool / Library | Purpose |
|---------------|---------|
| **Python 3** | Programming Language |
| **FastAPI** | Backend Framework |
| **Sentence Transformers** | Local Text Embeddings |
| **FAISS** | Vector Database / Similarity Search |
| **Google Gemini** | Large Language Model |
| **HTML, CSS, JavaScript** | Frontend |
| **PyPDF / PDF Parser** | Document Processing |

---

# ⚙️ Installation

## Clone the Repository

```bash
git clone <repository-url>
```

## Navigate to the Project Folder

```bash
cd amazon-rag-chatbot
```

## Create a Virtual Environment

### Windows

```bash
python -m venv .venv

.venv\Scripts\activate
```

### Linux/macOS

```bash
python -m venv .venv

source .venv/bin/activate
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

## Configure Environment Variables

Create a `.env` file and add your Google Gemini API key:

```text
GEMINI_API_KEY=YOUR_API_KEY
```

---

# ▶️ Running the Application

## Step 1 — Build the Vector Index

```bash
python -m app.ingest
```

## Step 2 — Start the FastAPI Server

```bash
uvicorn app.main:app --reload
```

Open your browser:

```text
http://localhost:8000
```

Example questions:

- What were Amazon's total net sales this quarter?
- How did AWS perform?
- What risks are mentioned in the report?
- Summarize operating cash flow.

---

# 📄 Using Your Own Documents

The chatbot can also work with custom PDF reports.

### Option 1 — Use a PDF URL

```bash
export SOURCE_URL="https://example.com/report.pdf"

python -m app.ingest --force
```

### Option 2 — Use a Local PDF

```bash
export LOCAL_SOURCE_PATH="data/source/my_report.pdf"

python -m app.ingest --force
```

---

# 📡 API Reference

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Chat Interface |
| `/api/health` | GET | Health Check |
| `/api/chat` | POST | Chat with the RAG system |
| `/api/reindex` | POST | Rebuild the vector index |

---

# ⚙️ Customization

You can easily customize the chatbot by modifying:

- Chunk Size
- Chunk Overlap
- Retrieval Top-K
- Gemini Model
- System Prompt
- Document Source

---

# 📢 Disclaimer

This chatbot is designed for educational purposes and demonstrates Retrieval-Augmented Generation using public financial reports. Responses are generated using retrieved document content and should not be considered financial or investment advice.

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

### 📄 Built using FastAPI, FAISS, Sentence Transformers & Google Gemini

</div>