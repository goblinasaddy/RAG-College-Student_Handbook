#  Amity Student Handbook RAG Assistant

A complete **Retrieval-Augmented Generation (RAG)** system that transforms the _Amity University Student Handbook_ into an interactive, queryable AI assistant.

This project demonstrates an end-to-end workflow using **Gemini**, **FAISS**, and **SentenceTransformers embeddings**, starting with experimentation in Jupyter Notebook and evolving into a clean, modular, production-ready codebase.

---

##  Features

-  Load and clean the Amity Student Handbook PDF
    
- Semantic text chunking
    
- Fast vector search using **FAISS**
    
- Embeddings using **all-MiniLM-L6-v2**
    
- LLM responses via **Google Gemini (gemini-2.5-flash)**
    
- Source-grounded answers
    
- Fully modular Python architecture
    
- Includes an experimental Jupyter notebook
    

---

## Project Structure

`Project/ │ ├── data/                       # Handbook PDF files ├── faiss_store/                # Saved FAISS index + metadata ├── notebooks/ │   └── experiment.ipynb        # Initial RAG experimentation │ ├── src/ │   ├── __init__.py │   ├── data_loader.py          # PDF loading + preprocessing │   ├── embedding.py            # Chunking + embedding pipeline │   ├── vectorstore.py          # FAISS index + metadata handling │   ├── search.py               # RAG pipeline (retrieval + LLM) │   └── utils.py                # optional helpers │ ├── README.md └── requirements.txt`

---

## System Architecture

`PDF Handbook → Data Loader      ↓ Text Chunker (RecursiveCharacterSplitter)      ↓ SentenceTransformer Embeddings (all-MiniLM-L6-v2)      ↓ FAISS Vector Store (Index + Metadata)      ↓ Top-K Retrieval for Query      ↓ Gemini LLM (gemini-2.5-flash)`

---

## Getting Started

### 1. Clone the repository

`git clone https://github.com/your-username/amity-handbook-rag.git cd amity-handbook-rag`

### 2. Create a virtual environment

`conda create -n rag-env python=3.10 -y conda activate rag-env`

### 3. Install dependencies

`pip install -r requirements.txt`

### 4. Add Gemini API key

Create a `.env` file:

`GEMINI_API_KEY=your_api_key_here`

---

## Usage

### 1. Run the prototype notebook

`jupyter notebook`

Open: `notebooks/experiment.ipynb`

---

### 2. Build the FAISS vector index

`python -m src.vectorstore`

---

### 3. Run the RAG search system

`python -m src.search`

Example query:

`What is ACADEMIC CALENDAR?`

---

## Example Queries

- “Explain the academic calendar.”
    
- “What are the attendance rules?”
    
- “How does internal assessment work?”
    
- “Describe the exam regulations.”
    

---

## Key Technologies

- **Gemini (2.5-flash)** — LLM for summarization and answers
    
- **FAISS** — vector similarity search
    
- **SentenceTransformers (all-MiniLM-L6-v2)** — embeddings
    
- **LangChain Text Splitters** — recursive chunking
    
- **Python, Jupyter Notebook**
    

---

## Future Improvements

- Add citation references in outputs
    
- Add reranking (Cross-Encoder)
    
- Build a Streamlit or FastAPI UI
    
- Multi-document ingestion support
    
- Conversation memory and chat mode
    

---

##  Author

**Aditya Kumar Singh**  
B.Tech AI — Amity University  
Aspiring AI Engineer | Focused on LLMs, RAG Systems, and Practical AI Engineering

---

## License

MIT License