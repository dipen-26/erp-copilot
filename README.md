# ERP Copilot

Ask a question about an ERP system's manuals and get an answer with citations, or a plain "not in the documents" when the manuals don't cover it. Every company (tenant) searches only its own documents.

> **Status: in development, started December 2026.** The checklist below shows what works today. Numbers go in this README only after they are measured.

<!-- When CI exists, add the badge here:
[![CI](https://github.com/dipen-26/erp-copilot/actions/workflows/ci.yml/badge.svg)](https://github.com/dipen-26/erp-copilot/actions/workflows/ci.yml)
-->
<!-- At v0.9, put the 60-second demo GIF here: ![Demo](docs/demo.gif) -->

## Why

ERP users ask the same questions every day: how do I cancel a submitted invoice, what happens to stock when goods are returned, where is the tax rate set. The answers are in long manuals that nobody reads.

A chatbot that answers one question well is easy. The real work is elsewhere:

- **Tenant isolation.** One company must never see another company's documents, on any code path.
- **Exact terms.** ERP questions are full of item codes, document numbers and field names, which pure vector search handles badly.
- **Saying "I don't know".** An answer that isn't in the documents should be refused, not guessed.
- **Measuring.** Every change to chunking, search or prompts is checked against a fixed question set, so "better" is a number.

I built 15+ modules of a multi-tenant ERP for retail, textile, pharma and food businesses, so this project starts from problems I have seen in production.

## How it works

```mermaid
flowchart LR
    M["PDF and Markdown manuals"] --> I["Ingest: parse, chunk, embed"]
    I --> DB[("PostgreSQL + pgvector<br/>every chunk tagged with its tenant")]
    U["Question + tenant"] --> API["FastAPI"]
    API --> S["Hybrid search<br/>full-text + vector, fused with RRF<br/>always filtered by tenant"]
    S --> DB
    S --> L["LLM answers only from the top chunks<br/>and cites them"]
    L --> A["Answer with citations,<br/>or 'not in the documents'"]
    E["Eval set: 50 questions"] -. "runs in CI" .-> API
```

1. **Ingest.** PDFs and Markdown are parsed with PyMuPDF, keeping headings and page numbers. Text is chunked, embedded in batches and stored with its tenant. Content is hashed, so running ingestion twice doesn't duplicate chunks.
2. **Search.** Postgres full-text search and pgvector similarity each return their best chunks, and reciprocal rank fusion merges the two lists. The tenant filter lives inside the search function, so no route can skip it.
3. **Answer.** The LLM gets the top chunks, numbered, and must cite them like `[3]`. Citations are checked against the chunks that were actually retrieved.
4. **Evaluate.** A golden set of 50 questions (single facts, multi-chunk, keyword-heavy, and ones the documents can't answer) is scored for hit@5, MRR and faithfulness on every pull request.

## Stack

FastAPI · PostgreSQL with pgvector · psycopg 3 · Pydantic settings · uv · pytest · Docker Compose · GitHub Actions

- **Embeddings:** an open sentence-embedding model with 384 dimensions, set by `EMBEDDING_MODEL`
- **LLM:** any OpenAI-compatible chat API, set in `.env`

## Progress

- [ ] Repo: FastAPI, Postgres with pgvector, Docker Compose, `/health`, pytest in GitHub Actions
- [ ] Ingestion: parse, chunk, embed in batches, store per tenant, safe to re-run
- [ ] `POST /search`: hybrid search with tenant filtering, and a test that tenant A never sees tenant B's chunks
- [ ] v0: two demo tenants seeded from public ERP manuals, architecture diagram
- [ ] Eval set of 50 questions with a runner for hit@5 and MRR
- [ ] `POST /ask`: answers with citations, refuses when the documents don't have the answer
- [ ] Judged faithfulness, and a check that every citation exists and belongs to the tenant
- [ ] Evals in CI on every pull request, with a comparison of chunk sizes and a reranker
- [ ] Streaming answers over SSE, with tokens, cost and latency logged per request
- [ ] Guardrails: prompt-injection documents in the eval set, made-up citations caught
- [ ] A small demo UI: question, streamed answer, sources with page numbers
- [ ] v0.9: demo GIF, cost per query and p95 latency
- [ ] v1.0 release

**After v1:** an agent with tools (document search and read-only, tenant-scoped SQL), the tools exposed as an MCP server, tracing with cost per request, and deployment on AWS.

## Results

Not measured yet. This table fills in once the eval runner exists and runs in CI.

| Setup | hit@5 | MRR | Faithfulness | p95 latency | Cost per query |
|---|---|---|---|---|---|
| Baseline | | | | | |

## Run it locally

Needs Docker and [uv](https://docs.astral.sh/uv/). These commands work as the matching milestones above are ticked.

```bash
git clone https://github.com/dipen-26/erp-copilot.git
cd erp-copilot
cp .env.example .env              # then fill in your keys
docker compose up -d              # Postgres with pgvector, and the API on port 8000
curl localhost:8000/health

uv run python -m app.ingest --tenant acme data/acme/
curl -X POST localhost:8000/search -H "Content-Type: application/json" \
     -d '{"tenant": "acme", "query": "How do I cancel a submitted sales invoice?", "k": 5}'

uv run pytest
uv run python -m evals.run        # prints hit@5 and MRR
```

## Project layout

```
app/
  main.py         FastAPI app: /health, /search, /ask
  settings.py     typed settings from .env
  db.py           connection and migrations
  ingest.py       python -m app.ingest --tenant <name> <folder>
  search.py       hybrid search, always filtered by tenant
evals/
  golden.jsonl    the question set
  run.py          scores a run and saves results/
tests/
docker-compose.yml
.env.example
```

## Demo data

Two demo tenants, each built from public product documentation:

| Tenant | Source | Licence |
|---|---|---|
| `acme` | [ERPNext documentation](https://docs.frappe.io/erpnext/introduction) | <!-- check and add before publishing --> |
| `globex` | [Odoo documentation](https://www.odoo.com/documentation/latest/applications.html) | <!-- check and add before publishing --> |

## Design choices

- **pgvector, not a separate vector database.** Vectors, metadata and tenant filters sit in one database with transactions, and there is one less service to run. To revisit if the index outgrows a single Postgres.
- **Hybrid search.** Full-text search catches the codes and numbers that embeddings miss; vector search catches questions worded differently from the manual.
- **Evals before features.** Retrieval is measured before answers are generated, so a bad answer can be traced to search or to the prompt.

## License

MIT
