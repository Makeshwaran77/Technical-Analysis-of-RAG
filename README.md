# Retrieval Augmented Generation (RAG) System

## Project Overview

This project demonstrates a simple implementation of a **Retrieval Augmented Generation (RAG)** pipeline.
The system retrieves relevant documents from a vector database and uses a Large Language Model (LLM) to generate accurate responses based on retrieved information.

## Features

* Text embedding using Sentence Transformers
* Vector similarity search using FAISS
* Context retrieval for question answering
* Response generation using Groq LLM

## Tech Stack

* Python
* Sentence Transformers
* FAISS
* NumPy
* Groq API

## Architecture

Documents → Embeddings → Vector Database (FAISS) → Similarity Search → LLM → Generated Answer

## Installation

```bash
pip install sentence-transformers faiss-cpu groq numpy
```

## Usage

1. Add your documents to the dataset.
2. Generate embeddings.
3. Store embeddings in FAISS.
4. Query the system to retrieve relevant context and generate responses.

## Future Improvements

* Add larger datasets
* Build a chatbot UI using Streamlit
* Convert notebook into modular Python scripts
* Improve retrieval accuracy
