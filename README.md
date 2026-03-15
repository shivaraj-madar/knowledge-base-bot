# Knowledge Base Bot

A local RAG (Retrieval-Augmented Generation) chatbot that answers questions from internal Markdown documents using HuggingFace embeddings, Chroma vector database, and a local LLM via LM Studio.

---

## Demo Output

```
You: How do I reset my password?

=== Answer ===
Visit https://accounts.nexora.internal/reset and enter your registered company
email address. Click "Send Reset Link" and check your recovery email for the
link (valid for 30 minutes). Click the link, enter a new password, and log in.

=== Sources ===
  • data\it_password_reset.md  (score: 0.821)
```

---

## Architecture

```
data/ (Markdown files)
      │
      ▼
ingest.py  ──► Chroma Vector DB (db/)
                      │
                      ▼
chat.py / evaluate.py  ──► LM Studio LLM  ──► Answer + Sources
```

| Component | Technology |
|---|---|
| Document loading | LangChain DirectoryLoader |
| Text splitting | RecursiveCharacterTextSplitter (Markdown-aware) |
| Embeddings | sentence-transformers/all-MiniLM-L6-v2 |
| Vector store | Chroma |
| LLM | LM Studio (local, OpenAI-compatible API) |

---

## Project Structure

```
knowledge-base-bot/
├── data/
│   ├── hr_leave_policy.md
│   ├── it_password_reset.md
│   ├── onboarding_steps.md
│   ├── expense_policy.md
│   ├── security_guidelines.md
│   └── meeting_etiquette.md
├── db/                      ← Chroma vector DB (auto-created by ingest.py)
├── ingest.py                ← Load, chunk, embed, store
├── chat.py                  ← Interactive Q&A chatbot
├── evaluate.py              ← Batch evaluation on test questions
├── config.py                ← All settings in one place
├── requirements.txt
└── README.md
```

---

## Setup

### 1. Clone & create virtual environment

```bash
git clone <your-repo>
cd knowledge-base-bot
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Mac/Linux
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Set up LM Studio

- Download from [lmstudio.ai](https://lmstudio.ai)
- Open LM Studio → **Discover** tab → search and download a model (e.g. `google/gemma-3-1b`)
- Go to **Local Server** tab → toggle **Start Server**
- Copy the exact model name shown in the dropdown into `config.py`

### 4. Run ingestion

```bash
python ingest.py
```

### 5. Start chatting

```bash
python chat.py
```

---

## Requirements (`requirements.txt`)

```
langchain
langchain-community
langchain-huggingface
langchain-chroma
langchain-openai
sentence-transformers
chromadb
```

Install all at once:

```bash
pip install -r requirements.txt
```

---

## Configuration (`config.py`)

```python
DATA_PATH = "data/"
CHROMA_PATH = "db/"

CHUNK_SIZE = 500          # characters per chunk
CHUNK_OVERLAP = 100       # overlap between chunks

TOP_K = 5                 # number of chunks to retrieve per query
SIMILARITY_THRESHOLD = 0.2  # minimum relevance score (0.0–1.0)

EMBEDDING_MODEL = "sentence-transformers/all-MiniLM-L6-v2"

LLM_BASE_URL = "http://localhost:1234/v1"
LLM_API_KEY = "lm-studio"
LLM_MODEL = "google/gemma-3-1b"   # must match LM Studio model name exactly
```

---

## How Ingestion Works (`ingest.py`)

1. **Load** — Scans `data/` recursively for all `*.md` files
2. **Split** — Breaks documents into overlapping chunks, respecting Markdown headings before falling back to paragraphs and sentences
3. **Hash** — Assigns an MD5 content hash to each chunk for deduplication
4. **Embed** — HuggingFace model converts each chunk into a vector
5. **Store** — Vectors saved to Chroma DB; duplicate chunks are skipped on re-runs

```bash
python ingest.py
```

---

## How Retrieval Works (`chat.py`)

1. User types a question
2. Question is embedded using the same HuggingFace model
3. Chroma finds the top-K most similar chunks by cosine similarity
4. Chunks scoring below `SIMILARITY_THRESHOLD` are filtered out
5. Remaining chunks are injected into a prompt as context
6. LM Studio LLM generates an answer based only on that context
7. Answer and source files are printed

```bash
python chat.py
```

---

## How Evaluation Works (`evaluate.py`)

Runs 20 predefined questions through the full RAG pipeline and reports how many were answered, with source attribution per question.

```bash
python evaluate.py
```

### Evaluation Results (google/gemma-3-1b)

| Metric | Value |
|---|---|
| Total questions | 20 |
| Answered | 19 (95%) |
| Fully correct | 13 (65%) |
| Partially correct | 2 (10%) |
| Incorrect / hallucinated | 4 (20%) |
| Not found | 1 (5%) |

---

## Troubleshooting

| Error | Fix |
|---|---|
| `ConnectionRefusedError` on port 1234 | Start LM Studio local server |
| `Not found in documents` for valid questions | Lower `SIMILARITY_THRESHOLD` to `0.1` |
| Embedding model download fails | Check internet connection; run `ingest.py` first to cache the model |
| Wrong or incomplete answers | Switch to a larger LLM (Gemma 3 4B or Mistral 7B) in LM Studio |
| Duplicate chunks on re-ingest | Already handled — MD5 hash deduplication skips existing chunks |

---

## Acknowledgements

Built with [LangChain](https://langchain.com), [Chroma](https://trychroma.com), [HuggingFace](https://huggingface.co), and [LM Studio](https://lmstudio.ai).
