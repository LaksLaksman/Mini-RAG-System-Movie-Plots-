# Movie Plot RAG System

## Table of Contents

* [Overview](#overview)
* [Folder Structure](#folder-structure)
* [Setup & Usage](#setup--usage)
* [Technologies Used](#technologies-used)

---

## Overview

This project is a **Retrieval Augmented Generation (RAG)** system designed to demonstrate a complete end‑to‑end RAG workflow:

**Data → Embedding → Retrieval → LLM → Structured Output**

The system is orchestrated using the **LlamaIndex** framework, which handles document ingestion, chunking, embedding, vector storage, retrieval, and LLM integration.

The dataset used in this project is the **Wikipedia Movie Plots Dataset**, available here:

* [https://www.kaggle.com/datasets/jrobischon/wikipedia-movie-plots](https://www.kaggle.com/datasets/jrobischon/wikipedia-movie-plots)

This dataset contains thousands of movies and their associated plot descriptions, which are embedded and used for contextual retrieval during queries.

---


## Folder Structure

```
project_root/
│
├── notebooks/
│   ├── preprocessing.ipynb       # Dataset cleaning, filtering, preprocessing steps
│   ├── pipeline.ipynb            # Main RAG workflow (data → embedding → retrieval → LLM → output)
│   └── sandbox.ipynb             # Experimental trials used during development
│
├── processed_data/               # Contains the filtered subset of the original dataset
|
├── data/                         # Contains preprocessed data
|
├── requirements.txt
└── README.md
```

### Notebook Details

* **preprocessing.ipynb**
  Contains all the steps used to prepare the dataset—filtering, cleaning, combining fields, and saving the processed output.

* **pipeline.ipynb**
  The main RAG workflow notebook.
  Run this notebook to execute the full pipeline and view the structured JSON outputs.

* **sandbox.ipynb**
  A notebook containing experiments, trials, and explorations performed while arriving at the final workflow.

---

## Setup & Usage

### Prerequisites

- Python 3.12.10
- OpenAI API key

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd <project-directory>
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**
   
   Set the following variables before running the notebooks:
   - `OPENAI_API_KEY`: Your OpenAI API key
   - `FILE_PATH`: Path to the directory containing processed data
   
   You can set these in your notebook or create a `.env` file:
   ```bash
   export OPENAI_API_KEY="your-api-key-here"
   export FILE_PATH="./processed_data/processed_250.csv"
   ```
5. **Select the virtual environment in Jupyter**
   
   Make sure to select the correct kernel (venv) in your Jupyter notebook before running

Once done, open **pipeline.ipynb**, run all cells, and the RAG system will be ready to use.

---

## Technologies Used

- **LlamaIndex**: RAG orchestration framework
- **OpenAI GPT**: Language model for response generation
- **Python**: Core programming language
- **Jupyter Notebooks**: Interactive development environment
- **Vector Embeddings**: Chroma vector DB used For semantic search and retrieval