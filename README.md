# Hybrid RAG Assistant – Invest Telangana Global Summit 2026

Pipeline: document (PDF/DOCX/TXT/MD) → **fixed-size chunks** (`CharacterTextSplitter`, `separator=""`)
→ Gemini embeddings → FAISS + plain-JSON chunks → **hybrid retrieval** (`BM25Retriever` + FAISS,
fused by `EnsembleRetriever`) → Gemini answer → Streamlit.

## Run (Windows PowerShell)
```powershell
python -m venv .venv ; .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env      # then put your GOOGLE_API_KEY in .env
streamlit run app.py
```
In the sidebar: upload files and press **Ingest**, or press **Index summit report (sample)**.
`python ingest.py` indexes the sample report from the command line. `pytest` runs offline tests.

If you used an older version, delete the `index_store` folder and ingest again.

## UI
Sidebar: API key/model · Ingest documents (+ fixed chunking settings) · Indexed documents
(stats, per-document delete, reload) · Hybrid retrieval (Top-K, BM25 k1/b, Gemini keyword
query rewriting, BM25-vs-dense weight) · Clear chat.

## Layout
- `src/hybrid_rag/config.py` validated settings; secrets only from env / Streamlit secrets
- `data_loader.py` allow-listed download, upload validation (type, size, magic bytes, name sanitising), loaders
- `ingestion.py` fixed chunking and ingest helpers
- `index_store.py` `IndexManager`: add / replace / remove / reload, SHA-256 manifest
- `retrieval.py` hybrid retriever, optional query rewriting, LCEL answer chain, input validation
- `models.py` Gemini factories; `exceptions.py` typed errors; `app.py` UI; `ingest.py` CLI

## Security notes
- No hard-coded keys; `.env` and `secrets.toml` are git-ignored. A key typed in the UI is session-only.
- FAISS metadata is a pickle, so every index file is verified against a SHA-256 manifest before
  `allow_dangerous_deserialization=True` is used. BM25 is rebuilt from plain JSON.
- Uploads: extension allow-list, 20 MB cap, magic-byte checks, sanitised names, temp files deleted.
- Prompts treat context/questions as untrusted; queries are length-limited and control chars stripped.
- Users see friendly errors; details go to server logs only.
