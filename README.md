# NCERT-DOC-Pipeline
Incremental document pipeline for NCERT textbooks (English + Hindi): parse, chunk, embed into pgvector, hybrid search, retrieval measured on an eval set.


# AI-Ready Document Pipeline for NCERT Content

An incremental pipeline that turns NCERT textbook PDFs (English and Hindi) into searchable, citation-ready chunks, with retrieval quality measured on a hand-written evaluation set.

## Problem

Question answering over textbooks only works as well as the data pipeline behind it. PDFs have messy layouts and Hindi text often extracts badly. Re-embedding everything on each run is wasteful, and without an evaluation set nobody can tell whether a change to chunking actually helped.

This project focuses on the data-engineering side: idempotent ingestion, change detection, quality checks and measurement.

PDFs are **not** committed to this repo. A download script fetches them from the public NCERT source.

## Architecture

```
PDFs -> MinIO raw/ -> parse (PyMuPDF / Docling) -> chunk -> embed (Ollama bge-m3)
                                                              |
                                                 Postgres + pgvector
                                                              |
                                                FastAPI (/search, /ask)

Airflow orchestrates the whole flow.
```

```mermaid
flowchart LR
    DL["Download script"] --> RAW["MinIO raw/<br/>NCERT PDFs"]
    RAW --> H{"SHA-256<br/>seen before?"}
    H -->|yes| SK["skip"]
    H -->|no| P["Parse<br/>PyMuPDF + Docling"]
    P -->|failed| DLQ[("dead-letter table")]
    P --> C["Chunk<br/>section-aware"]
    C --> E["Embed<br/>Ollama bge-m3"]
    E --> V[("Postgres<br/>pgvector + tsvector")]
    V --> API["FastAPI<br/>/search, /ask"]
    AF["Airflow"] -.-> P
```

## Design decisions

- **Idempotent ingestion:** SHA-256 content hash, exact duplicates are skipped.
- **Dead-letter table** for PDFs that fail to parse, instead of failing the whole run.
- **Two parsers compared:** PyMuPDF and Docling, with page numbers preserved for citations.
- **Two chunking strategies compared:** fixed size (500 tokens, 50 overlap) and section-aware.
- **Incremental embedding:** unchanged content is skipped, changed chunks are re-embedded, deleted documents have orphan chunks removed, and an embedding model change triggers a backfill.
- **Near-duplicate detection** with MinHash.
- **Hybrid search:** pgvector similarity combined with Postgres full-text search.
- **Structured LLM extraction** (subject, class, chapter, topic, concept type) with Pydantic validation, retries and caching by chunk hash. Extracted fields are used as search filters.
- **Measured, not assumed:** recall@5 and MRR on a 50–100 question evaluation set, comparing PyMuPDF + fixed chunks, Docling + section-aware chunks, and hybrid search.
- **Quality checks:** empty, tiny and oversized chunks, missing embeddings, orphan rows.

## API

- `GET /search`: top-5 chunks with book and page
- `POST /ask`: answer with citations (book, page)

## Tech stack

Python, PyMuPDF, Docling, Postgres + pgvector, Ollama (bge-m3), FastAPI, Airflow, MinIO, datasketch, pytest, GitHub Actions
