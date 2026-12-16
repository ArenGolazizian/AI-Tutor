# AI Tutor

A study assistant that answers from course PDFs. It finds the relevant passages with keyword and embedding search, passes them to a language model, and returns an explanation, feedback on an answer, practice problems or flashcards. A FastAPI backend tracks each tenant's token usage against a quota, and there are two Streamlit apps: one for students and one for administration.

This is a demo project. It has no authentication and has not been run in production. See [Limits](#limits).

## Demo

### Student interface
![Student app](demo/User_app.gif)

### Admin dashboard
![Admin dashboard](demo/admin_app.gif)

## How it works

1. **Ingestion.** At startup the server reads every PDF in `data/demo/` with pdfplumber, attaches the subject and grade from `metadata.csv`, and splits the text recursively on paragraph, line and sentence separators, up to 512 tokens per chunk.
2. **Retrieval.** Each query runs through BM25 (keywords) and through `all-MiniLM-L6-v2` embeddings in a FAISS index. The two rankings are merged with reciprocal rank fusion.
3. **Generation.** The top passages and a prompt for the chosen mode and grade level go to a model on OpenRouter.
4. **Quotas.** A middleware checks the tenant in the `X-Tenant-ID` header before each request. Token usage is recorded in SQLite.

| Mode | Endpoint | What it returns |
|---|---|---|
| Explain | `POST /api/v1/explain` | A step-by-step explanation at the chosen grade level |
| Check | `POST /api/v1/mark` | Feedback on a student's answer |
| Practice | `POST /api/v1/example` | Practice problems at three difficulty levels |
| Flashcards | `POST /api/v1/flashcards` | Question and answer pairs |

| Tier | Daily tokens | Monthly tokens |
|---|---|---|
| Free | 10,000 | 100,000 |
| Pro | 100,000 | 1,000,000 |
| Enterprise | Unlimited | Unlimited |

**Built with:** FastAPI, SQLite, Streamlit, pdfplumber, tiktoken, Sentence-Transformers, FAISS, rank-bm25, and OpenRouter through the OpenAI client.

## Setup

Use **Python 3.11**. Some pinned packages have no ready-made builds for 3.13. You also need an [OpenRouter](https://openrouter.ai) API key.

```bash
git clone https://github.com/ArenGolazizian/AI-Tutor.git
cd AI-Tutor
python3.11 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env             # then add your OPENROUTER_API_KEY

python scripts/generate_demo_data.py
python scripts/setup_demo_tenants.py
```

Run each of these in its own terminal:

```bash
uvicorn src.api.main:app --reload
```
```bash
streamlit run streamlit_user_app.py --server.port 8501
```
```bash
streamlit run streamlit_admin_app.py --server.port 8502
```

The interactive API documentation is at `http://localhost:8000/docs`. To use your own documents, put the PDFs in `data/demo/`, add a row for each to `metadata.csv`, and restart the server.

The model is set by `DEFAULT_MODEL` in `.env`. Model calls are charged to your OpenRouter account. Quota tiers are set by `TIER_LIMITS` in `src/core/database.py`.

## Tests

`tests/test_ingestion.py` and `tests/test_retrieval.py` run without a server or an API key:

```bash
pytest tests/test_ingestion.py tests/test_retrieval.py
```

The other test files are scripts that call a running server or the model, so they need both a server and a key.

## Limits

- **Answers can be wrong.** The model is given the retrieved passages, but nothing checks that its answer follows from them.
- **Retrieval quality has not been measured.**
- **No authentication.** The tenant ID is a plain header and the admin endpoints are open, so don't expose the server to a network.
- **Tenants share the same documents.** Only quotas and usage are separate.
- **No upload feature.** Documents are read from a folder at startup.

Known bugs:

- An unknown tenant ID returns a 500 error instead of a clear message.
- Quota windows mix local time and UTC, so usage near the edge of a window can be missed.
- The chunker does not merge short pieces, so text with many short paragraphs produces many very small chunks.
- Model calls block the server, so requests are handled one at a time.

## Structure

```
src/api/      FastAPI app, routes, admin endpoints, quota middleware
src/core/     ingestion, chunking, retrieval, prompts, model client, quota database
scripts/      demo PDFs and demo tenants
tests/        tests
streamlit_user_app.py, streamlit_admin_app.py
```

## License

[MIT](LICENSE)
