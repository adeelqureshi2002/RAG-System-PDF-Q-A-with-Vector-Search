# RAG System

A production-style **Retrieval-Augmented Generation (RAG)** application for ingesting PDF documents and answering questions about them using OpenAI embeddings and GPT.

## What It Does

This project lets you:

1. **Upload PDFs** through a Streamlit web UI
2. **Ingest documents** by chunking text, generating embeddings, and storing vectors in [Qdrant](https://qdrant.tech/)
3. **Ask questions** about your uploaded PDFs and receive AI-generated answers grounded in retrieved context

### Architecture

```
Streamlit UI  -->  Inngest (workflow orchestration)  -->  FastAPI backend
                                                          |
                                                          +--> OpenAI (embeddings + GPT-4o-mini)
                                                          +--> Qdrant (vector search)
```

| Component | Role |
|-----------|------|
| `streamlit_app.py` | Web UI for uploading PDFs and asking questions |
| `main.py` | FastAPI app with Inngest functions for ingest and query |
| `data_loader.py` | PDF loading, text chunking, and OpenAI embeddings |
| `vector_db.py` | Qdrant vector storage and similarity search |

### Inngest Functions

- **RAG: Ingest PDF** (`rag/ingest_pdf`) — loads a PDF, chunks it, embeds the chunks, and upserts them into Qdrant
- **RAG: Query PDF** (`rag/query_pdf_ai`) — embeds a question, retrieves relevant chunks, and generates an answer with GPT-4o-mini

## Prerequisites

- **Python 3.13+**
- **[uv](https://docs.astral.sh/uv/)** (recommended) or pip
- **[Docker](https://www.docker.com/)** (for running Qdrant locally)
- **[Node.js](https://nodejs.org/)** (for the Inngest dev server)
- **OpenAI API key** with access to `text-embedding-3-large` and `gpt-4o-mini`

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/adeelqureshi2002/RAG-System.git
cd RAG-System
```

### 2. Install Python dependencies

```bash
uv sync
```

Or with pip:

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -e .
```

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_openai_api_key_here

# Optional — defaults shown
INNGEST_API_BASE=http://127.0.0.1:8288/v1
```

### 4. Start Qdrant

Run Qdrant in Docker (persists data to the local `qdrant_storage` folder):

```bash
docker run -p 6333:6333 -v "%cd%/qdrant_storage:/qdrant/storage" qdrant/qdrant
```

On Linux/macOS, use `$(pwd)/qdrant_storage` instead of `%cd%/qdrant_storage`.

Qdrant will be available at `http://localhost:6333`.

### 5. Start the FastAPI backend

In a new terminal:

```bash
uv run uvicorn main:app --reload
```

The API runs at `http://127.0.0.1:8000`.

### 6. Start the Inngest dev server

In another terminal:

```bash
npx inngest-cli@latest dev -u http://127.0.0.1:8000/api/inngest --no-discovery
```

The Inngest dashboard is available at `http://localhost:8288`.

### 7. Start the Streamlit UI

In another terminal:

```bash
uv run streamlit run streamlit_app.py
```

Open the URL shown in the terminal (typically `http://localhost:8501`).

## Usage

1. Open the Streamlit app in your browser.
2. Upload a PDF — this triggers the ingest workflow via Inngest.
3. Wait for ingestion to complete (check the Inngest dashboard at `http://localhost:8288` for status).
4. Type a question in the form and click **Ask**.
5. The app retrieves relevant chunks from Qdrant and returns an AI-generated answer with source references.

## Project Structure

```
.
├── main.py            # FastAPI + Inngest workflow functions
├── streamlit_app.py   # Web UI
├── data_loader.py     # PDF loading, chunking, embeddings
├── vector_db.py       # Qdrant client wrapper
├── custom_types.py    # Pydantic models for workflow I/O
├── pyproject.toml     # Dependencies and project metadata
├── uploads/           # Uploaded PDFs (gitignored)
└── qdrant_storage/    # Local Qdrant data (created at runtime)
```

## Tech Stack

- **FastAPI** — API server
- **Inngest** — durable workflow orchestration with step retries and observability
- **Streamlit** — frontend UI
- **OpenAI** — `text-embedding-3-large` for embeddings, `gpt-4o-mini` for answers
- **Qdrant** — vector database for semantic search
- **LlamaIndex** — PDF reading and sentence splitting

## License

MIT
