# RAG API — Personal Profile Retrieval-Augmented Generation

A learning project that builds a **Retrieval-Augmented Generation (RAG)** API server using locally-hosted LLMs and vector search. Ask questions about user profiles and get answers grounded in retrieved context — all running offline with no cloud dependencies.

---

## Project Structure

```
├── main.py                   # FastAPI server with RAG endpoints
├── build_knowledge_base.py   # Seeds ChromaDB from profile.txt
├── profile.txt               # Sample user profile data
├── chroma_db/                # Persistent vector store (auto-created)
└── README.md
```

## Architecture

```
 Client ──► FastAPI Server ──► ChromaDB (Vector Store)
                    │
                    └──────────► Ollama (Embeddings + LLM)
                                      │
                               nomic-embed-text  (embeddings)
                               qwen2.5:0.5b      (generation)
```

The RAG pipeline follows the classic **Retrieve → Augment → Generate** pattern:

1. **Indexing** — Text is split into paragraph chunks and embedded into ChromaDB with metadata
2. **Retrieval** — User questions are embedded and searched against the vector store (optionally filtered by user)
3. **Augmentation** — Retrieved chunks are injected into a prompt template alongside the question
4. **Generation** — The augmented prompt is sent to a local LLM for a grounded answer

## Endpoints

### `POST /documents`
Submit a user profile. The content is chunked by paragraph and stored in ChromaDB.

```json
{
  "user_name": "Manan Aggarwal",
  "content": "..."
}
```

### `GET /ask`
Ask a question. Results can be filtered to a specific user's profile data.

```
GET /ask?question=What does Manan know?&user=Manan Aggarwal
```

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | FastAPI + Uvicorn |
| Vector Store | ChromaDB (persistent, SQLite + binary index) |
| Embeddings | `nomic-embed-text` via Ollama |
| LLM | `qwen2.5:0.5b` via Ollama |
| Language | Python 3.14 |
| Data Validation | Pydantic |

## Running the Project

**Prerequisites:** Ollama running at `http://localhost:11434` with the required models:

```bash
ollama pull nomic-embed-text
ollama pull qwen2.5:0.5b
```

**Seed the vector database:**

```bash
python build_knowledge_base.py
```

**Start the API server:**

```bash
uvicorn main:app --reload
```

## Learning Journey

This project evolved through distinct learning stages:

1. **Basic RAG** — A single-user prototype (still visible as commented code in `main.py`) that simply retrieved chunks and generated answers for one hardcoded profile.

2. **Multi-User with Metadata Filtering** — Extended the schema with `user_name` metadata, allowing users to be isolated. The `/ask` endpoint gained an optional `user` query parameter that maps to ChromaDB's `where` filter for precise retrieval.

3. **Document Ingestion Endpoint** — Added `POST /documents` to dynamically add new profiles at runtime, transforming the system from a static demo into a live, extensible API.

### Key Concepts Explored

- **Vector embeddings** — Converting semantics into mathematical vectors for similarity search
- **Chunking strategies** — Paragraph-level splitting for granular retrieval
- **Metadata filtering** — Scoping retrieval to relevant subsets of data
- **Prompt engineering** — Crafting prompts that include retrieved context for grounded generation
- **Local-first architecture** — Running everything offline with Ollama, no API keys or cloud costs

## License

MIT
