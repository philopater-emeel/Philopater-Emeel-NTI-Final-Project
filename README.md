# RAG-Powered Document Assistant

> An ITI final project for asking grounded questions about Data Structures and Algorithms.

A Retrieval-Augmented Generation (RAG) web application that answers questions about **Stacks, Queues, Binary Search Trees, Huffman Coding, and Sorting Algorithms**. It retrieves relevant source passages with ChromaDB, generates context-grounded responses with a local Ollama model, and presents cited answers through a Streamlit interface.

## Live Demo

- **[GitHub Pages Demo](https://mohamedattamohamed.github.io/Mohamed-Atta-ITI-Final-Project/)** - static showcase with sample questions and answers. It does not call the RAG backend.
- **[Deploy the Streamlit app](https://share.streamlit.io/deploy?repository=MohamedAttaMohamed%2FMohamed-Atta-ITI-Final-Project&branch=main&mainModule=frontend%2Fapp.py)** - opens Streamlit Community Cloud deployment for this repository. A deployed FastAPI backend is required for live question answering.

The GitHub Pages showcase is deployed from [`docs/`](docs/) by GitHub Actions. The Streamlit link starts deployment; it is not an already-hosted app.

## About the Project

- **Domain:** Data Structures and Algorithms
- **Document coverage:** Stacks and Queues, Trees and Huffman Coding, and Sorting Algorithms
- **Track:** Core Track - Text-based RAG Assistant
- **Retrieval:** Dense embeddings with `all-MiniLM-L6-v2`
- **Vector store:** Persisted ChromaDB collection
- **Generation:** Ollama `llama3.2` with a context-grounded fallback
- **Response format:** Answer plus cited source file names

## Features

- Ask natural-language questions from a chat interface
- Retrieve the most relevant document chunks with similarity search
- Generate answers grounded in retrieved context
- Display source citations for every retrieved response
- Check backend availability from the Streamlit sidebar
- Rebuild the vector store from source documents
- Use a fallback synthesizer when the Ollama service is unavailable

## Technologies

| Area | Technologies |
|---|---|
| Language | Python |
| Backend | FastAPI, Uvicorn, Pydantic, Pydantic Settings |
| Frontend | Streamlit, Requests |
| RAG / Embeddings | Sentence Transformers, `all-MiniLM-L6-v2` |
| Vector Database | ChromaDB |
| LLM | Ollama, `llama3.2` |
| Notebook / Data | Jupyter Notebook, Pandas |
| Testing | Pytest, FastAPI TestClient, HTTPX |
| Containerization | Docker |
| Configuration | python-dotenv |

## RAG Pipeline

```text
Source documents
      |
      v
Character chunking with overlap
      |
      v
Sentence-Transformers embeddings
      |
      v
Persisted ChromaDB vector store
      |
      v
Similarity retrieval (top 4 chunks)
      |
      v
Ollama generation with grounded context
      |
      v
Streamlit answer + cited sources
```

## Architecture

```
┌─────────────────┐      HTTP POST      ┌──────────────────┐      Similarity      ┌───────────────────┐
│   Streamlit     │ ───────────────────▶│     FastAPI      │ ───────────────────▶ │     ChromaDB      │
│   Frontend      │      /query         │     Backend      │       Search         │   Vector Store    │
│  (Port 8501)    │ ◀────────────────── │   (Port 8000)    │                      └───────────────────┘
└─────────────────┘      JSON Resp      └────────┬─────────┘                                │
                                                 │                                          │
                                                 ▼                                          ▼
                                        ┌──────────────────┐                       ┌───────────────────┐
                                        │    Ollama LLM    │                       │  Grounded Prompt  │
                                        │   (llama3.2)     │                       │  + Citations      │
                                        └──────────────────┘                       └───────────────────┘
```

## Project Structure

```
rag-assistant-project/
├── data/
│   └── raw/                       # Source documents
├── notebooks/
│   └── rag_pipeline.ipynb         # Preparation, chunking, embeddings, and evaluation
├── backend/
│   ├── app/
│   │   ├── main.py                # FastAPI entry point and lifespan setup
│   │   ├── api/routes/query.py    # Health and query endpoints
│   │   ├── core/config.py         # Environment-backed settings
│   │   ├── schemas/query.py       # Pydantic schemas (QueryRequest, QueryResponse)
│   │   ├── services/
│   │   │   ├── retrieval.py       # Vector store loading and similarity search
│   │   │   └── generation.py      # Prompt building and Ollama integration
│   │   └── utils/logging_config.py
│   ├── data/vector_store/         # Persisted ChromaDB collection
│   ├── tests/test_query.py        # Pytest suite with TestClient
│   ├── requirements.txt
│   ├── .env.example
│   └── Dockerfile
├── frontend/
│   ├── app.py                     # Streamlit chat interface with sidebar status
│   ├── api_client.py              # FastAPI client
│   ├── .env.example
│   └── requirements.txt
├── .gitignore
└── README.md
```

## Setup & Running Instructions

### Prerequisites

- Python 3.10 or newer
- Ollama with the `llama3.2` model
- Optional: Docker

### 1. Install Ollama and the model

```bash
ollama pull llama3.2
ollama serve
```

### 2. Create a Python environment

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS/Linux
source .venv/bin/activate
```

### 3. Rebuild the Vector Store

Install the backend dependencies and run the pipeline:

```bash
python -m pip install -r backend/requirements.txt
python run_pipeline_notebook.py
```

The pipeline reads documents from `data/raw/`, creates embeddings, and persists ChromaDB data under `backend/data/vector_store/`.

### 4. Configure the Backend

Copy the example environment file and adjust values if needed:

```bash
cd backend
copy .env.example .env
```

On macOS/Linux, use `cp .env.example .env`.

### 5. Run the FastAPI Backend

```bash
uvicorn app.main:app --reload --port 8000
```

Health check: [http://localhost:8000/health](http://localhost:8000/health)

API documentation: [http://localhost:8000/docs](http://localhost:8000/docs)

### 6. Configure and Run the Streamlit Frontend

In a second terminal:

```bash
cd frontend
copy .env.example .env
python -m pip install -r requirements.txt
streamlit run app.py
```

On macOS/Linux, use `cp .env.example .env`.

Open [http://localhost:8501](http://localhost:8501) in your browser.

### Deploying Streamlit Community Cloud

1. Deploy the FastAPI backend to a public host and prepare its HTTPS base URL.
2. Select **Deploy the Streamlit app** above and deploy `frontend/app.py` from the `main` branch.
3. In the Streamlit app settings, add the backend URL as a secret:

   ```toml
   API_BASE_URL = "https://your-backend.example.com"
   ```

The frontend reads `API_BASE_URL` from Streamlit secrets or the environment. The backend must allow the deployed Streamlit origin in its `FRONTEND_ORIGIN` setting and must have its vector store and an Ollama-compatible generation service configured.

## API Reference

### `POST /query`

```bash
curl -X POST http://localhost:8000/query \
  -H "Content-Type: application/json" \
  -d '{"question": "How does a Stack work and what is LIFO?"}'
```

**Response:**
```json
{
  "answer": "A Stack is an abstract linear data type in which items are inserted and deleted at only one end, called the top of the stack...",
  "sources": [
    "dsa_unit1_stacks_queues.txt"
  ]
}
```
