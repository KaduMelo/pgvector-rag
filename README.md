# RAG Knowledge Chat

Knowledge Chat with RAG using Python, LangChain (v1) and Postgres with pgvector.

The project implements a complete RAG pipeline in small, independent modules:
ingestion and chunking of Markdown documents, vector indexing in Postgres,
**query planner** (the model interprets the question and plans the search before retrieval),
vector search filtered by metadata, and answers with sources. The example knowledge base is the
internal documentation of a fictional SaaS company (FCAI), but the structure works for
any Markdown document base with metadata.

## How it works

Flow of a question in the chat:

```
user question
   │
   ▼
query planner (model, structured output)
   │        └── ambiguous question? → returns a clarifying question and stops
   ▼
vector search in pgvector
   (normalized question + exact terms, with metadata filters)
   │
   ▼
reranking (model, structured output)
   │        └── no chunk supports the answer? → answers "not found" and stops
   ▼
answer model (structured output)
   │
   ▼
Answer + Sources (sources are assembled by the application, not by the model)
```

The chat model is called at exactly three points: in the query planner, in reranking, and
in the final answer. Ingestion and indexing never call the chat model — only the
embeddings model.

This flow lives in `app/rag_pipeline.py` and is the same across both usage modes: the
terminal chat (`app/rag_chat.py`) and the HTTP API (`app/api.py`).

## Requirements

- Python 3.11+
- Docker and Docker Compose
- An OpenAI API key

## Setup

1. Create the `.env` from the example and fill in `OPENAI_API_KEY` (the example already
   includes the chat model, embeddings model, and database URL):

   ```bash
   cp .env.example .env
   ```

2. Start Postgres with pgvector:

   ```bash
   docker compose up -d
   ```

3. Create the virtual environment and install dependencies:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

4. Validate environment, connection, and pgvector extension:

   ```bash
   python -m app.main
   ```

## Preparing the knowledge base

```bash
python -m app.ingest   # reads, validates, and generates chunks (data/chunks.jsonl)
python -m app.index    # generates embeddings and indexes into pgvector
```

`ingest` validates the front matter of each document (required metadata: `title`,
`tenant`, `product`, `plan`, `doc_type`, `version`, `status`, `visibility`) and fails with
a clear error when something is missing. Chunking preserves the Markdown structure
(`MarkdownHeaderTextSplitter` by sections, then `RecursiveCharacterTextSplitter` with
`chunk_size=900` and `chunk_overlap=150`), and each chunk carries the document's metadata
plus its own (`chunk_id`, `source_file`, `chunk_index`, `section`,
`content_length`, `document_hash`).

Each chunk is prefixed with a **context header** (title, type, product, plan,
version, and section) before being indexed. Metadata does not go into the embedding — only
into the filter — so this header is what makes a chunk taken from the middle of a document
self-explanatory for search and for the final prompt. The `--no-context-header` flag generates
chunks without the header, useful for comparing retrieval quality with and without it.

`index` writes the chunks to the `fcai_knowledge_base` table using `chunk_id` as the id
(`PGEngine` + `PGVectorStore`, the current `langchain-postgres` API) and reindexes **only what
changed** since the last run — see the section below.

## Incremental indexing

The pgvector index stays consistent as documents change, without ever
reindexing everything:

- `python -m app.ingest` generates `data/chunks.jsonl` with a `document_hash` (SHA256 of
  the full file, front matter included) in each chunk. The `chunk_id` is
  **deterministic** — `file` + hash prefix + position, e.g.:
  `product-support-sla-8f3a91c2b4d0-0001` — so the same content always produces the
  same ids, and an edited document produces new ids.
- `python -m app.index` compares the current chunks with the manifest from the last indexing run
  (`data/index_manifest.json`) and classifies each document:

  | State | Action |
  |---|---|
  | `new` | indexes the document's chunks |
  | `changed` | deletes the old chunks (ids from the manifest) and indexes the new ones |
  | `removed` | deletes the old chunks from the index |
  | `unchanged` | does nothing (no embedding calls) |

- At the end, the manifest is rewritten with the current state (hash, metadata, and `chunk_ids`
  per document). Running `index` twice in a row does not duplicate anything and does not spend
  embeddings; changing a document replaces only its chunks; removing a document
  (and running `ingest` + `index`) cleans up orphaned chunks from the index.
- `python -m app.index --force` deletes all chunks registered in the manifest and
  reindexes all current chunks, rebuilding the index from scratch.
- Without a manifest (first indexing run) the table is recreated from scratch, since there is no way
  to know what already exists in it.
- The chat **never** reindexes documents at runtime: indexing only happens via
  `app.ingest` + `app.index`.

## Using the chat

```bash
python -m app.rag_chat                # the RAG chat
python -m app.rag_chat --debug        # prints the QueryPlan, the retrieved chunks, and the selected ones
python -m app.rag_chat --show-prompt  # prints the planner, reranker, and answer prompts
python -m app.rag_chat --no-rerank    # skips reranking (uses the first 4 from retrieval)
```

Type `exit` or `quit` to leave.

The answer model returns structured output (`answer`, `has_answer`,
`used_chunk_ids`) and is instructed to answer **based only on the retrieved
context**. **Sources are not written by the model**: the application assembles them by cross-referencing
`used_chunk_ids` with the metadata of the chunks actually retrieved (`source_file`,
`title`, `section`, `version`) — invented IDs are discarded. When the context does not
support an answer, the chat says there isn't enough information and prints
`Sources: No sources.`.

Questions to see the planner at work (with `--debug`):

- What if there's a serious problem on Enterprise? → normalizes to P1 + SLA, `plan=enterprise`
- How does support work on the company's plan? → ambiguous, asks for clarification
- What's the support email? → `doc_types` includes `sla` (the email lives in the SLA doc)
- What happens if I exceed the ingestion quota? → `plan=null`, the answer covers all three plans

## API

The same pipeline from the terminal is exposed as an HTTP API with FastAPI:

```bash
uvicorn app.api:app --reload
```

The API **does not run ingestion or indexing** — `/chat` only queries the index already
built in Postgres. Before using it, prepare the knowledge base:

```bash
python -m app.ingest
python -m app.index
```

Endpoints:

- `GET /health` → `{"status": "ok"}`
- `POST /chat` → runs the full pipeline (planner → retrieval → reranking → answer)

```bash
curl -X POST http://127.0.0.1:8000/chat \
  -H 'Content-Type: application/json' \
  -d '{"question": "What is the SLA for P1 incidents on the Enterprise plan?"}'
```

Optional request fields: `debug` (default `false`) includes the query plan,
the retrieved chunks, and `selected_chunk_ids` in the response; `use_rerank` (default `true`) allows
skipping reranking. An empty question returns `400`; an ambiguous question returns the
clarifying question with `needs_clarification=true`. Sources are assembled by the application,
never by the model, and the API does not expose prompts or secrets.

The `test.http` file at the root has all these requests ready for the VS Code
**REST Client** extension.

## Pipeline observability

Each pipeline run generates a `request_id` (UUID), measures the time of each step
(`query_planning_ms`, `retrieval_ms`, `reranking_ms`, `answer_generation_ms`,
`total_ms`) and aggregates tokens consumed per model (`model_usage`, via
LangChain's `UsageMetadataCallbackHandler` — cost is not calculated because
LangChain does not provide pricing, only tokens).

- **In the API**, `debug=true` returns diagnostic information: `request_id`,
  `query_plan`, `retrieved_chunks`, `selected_chunk_ids`, `timings`, and
  `model_usage`. With `debug=false` the response stays lean, without any of that.
- **In the terminal**, `--debug` shows the query plan, the retrieved chunks, the
  selected ones, and a `Pipeline debug` block with the `request_id`, the timings, and
  tokens per model.
- **Structured logs**: every run emits a JSON line to stdout with
  `request_id`, `has_answer`, `needs_clarification`, `used_rerank`, chunk
  counts, `source_files`, `timings`, and `model_usage` (tokens per model) — enough
  to audit the pipeline **without**
  exposing prompts, full context, documents, or credentials. On error, the
  line includes `error_type` and `error_message`, and the API responds with `500` and a
  generic message (no stack trace).
- Ingestion and indexing remain separate from runtime: observability doesn't change the
  fact that the chat and API only query the existing index.

## The query planner

The question the user types is almost never the best question to search the database with.
Before retrieval, the chat makes a call to the model with structured output
(`QueryPlan`, in `app/query_planner.py`) that interprets the question and plans the search.
Each field of the plan has a concrete effect:

| Field | What it does |
| --- | --- |
| `normalized_question` | self-explanatory rewrite of the question; this is the text used for semantic search |
| `exact_terms` | literals (P1, SSO, 99.9%…) appended to the search text, so the embedding doesn't lose them |
| `doc_types` | becomes a `doc_type IN (...)` filter |
| `plan` | becomes a `plan IN [plan, "all"]` filter |
| `needs_clarification` | stops the flow before retrieval and returns a clarifying question |

The original question remains the one the final model answers — the normalized one only serves
for the search.

### Filters: what belongs to the model and what belongs to the application

The model **only suggests content filters** (`doc_types` and `plan`). Safe filters
are fixed in the application, and the model never decides on them:

```python
SAFE_FILTERS = {"tenant": "fcai", "product": "fcai-cloud", "status": "published"}
```

Tenant, product, status, and authorization are the application's responsibility — letting the
model choose these would mean giving up access control.

### The filter is exclusionary: `doc_types` is a generous list

The metadata filter runs **before** the semantic search, like a `WHERE`: whatever doesn't
pass it can never be retrieved, even if it contains exactly the answer. Since the
filter comes from a model guess, it needs to be generous — the planner lists **all**
the types that might contain the answer, not just one:

| Question | `doc_types` | Where the answer lives |
| --- | --- | --- |
| How much does the Pro plan cost? | `plan`, `policy` | pricing section of `pro-plan.md` |
| Does Enterprise have SSO and SCIM? | `plan`, `product` | `enterprise-plan.md` |
| P1 response time on Enterprise? | `plan`, `sla` | `enterprise-plan.md` + `product-support-sla.md` |

When it's not possible to know, the list stays empty and **no type filter is applied**.
Filtering increases precision and hurts recall; when in doubt, it's better to search everything.

For the same reason, the type catalog in the planner's prompt describes what each type
**actually contains**, not what the name suggests — `sla` also covers support
channels and maintenance windows; `company` also covers the contact emails of
every department. The planner only sees the knowledge base through this catalog.

### When the planner asks for clarification

Only when the question has more than one reasonable reading, each leading to a
different answer. Two questions that look alike are handled differently:

- a question that **points to a specific plan without naming it** ("my plan", "the company's
  plan") → ambiguous: asks for clarification instead of guessing;
- a question that **doesn't mention any plan** → a single reading, whose answer just
  varies by plan: `plan=null` and the answer covers all of them.

### The contract between the planner and the index

`DocType` and `Plan` are `Literal`s: structured output guarantees the planner never
invents a type. The other side of that guarantee: a newly indexed `doc_type` that the planner
doesn't know about can never be chosen — its documents would silently disappear from every
filtered search. That's why the chat validates the contract on startup
(`ensure_planner_covers_index()`): the distinct `doc_type` and `plan` values from the
index are compared with what the planner knows, and the chat exits with a clear instruction
when something is unknown:

```
The index has metadata the planner does not know: faq. Update DocType/Plan and the
catalog in PLANNER_SYSTEM_PROMPT (app/query_planner.py).
```

### Design decisions

- **`temperature=0`** — the planner is a classifier: the same question has to produce
  the same plan, including the decision to ask for clarification.
- **`TOP_K=8`** — retrieval is intentionally generous: it brings extra candidates for
  reranking to choose from, instead of cutting off the answer too early.

## Reranking

Retrieval optimizes for **recall**: it brings up to 8 candidates that might help. Reranking
(`app/rerank.py`) optimizes for **precision**: a model call with structured output
(`RerankResult`) receives the original question, the normalized question, the exact terms, and
the candidates, and selects **at most 4 chunk_ids** that directly help answer it
— preferring specific chunks over generic ones and chunks that contain the exact terms.
Only the selected ones enter the final prompt and the sources.

The reranker also acts as a safety gate: when no candidate supports the
answer, it returns an empty list and the chat answers "not found" **without calling the
final model** — irrelevant candidates never reach the answer prompt. IDs
outside the candidates are discarded by the application, the same way sources are.

To inspect and compare:

- `--debug` shows the retrieved chunks (candidates) and then the selected ones;
- `--show-prompt` shows all three prompts, in order: planner, reranker, and final answer;
- `--no-rerank` skips reranking and sends the first 4 from retrieval straight to the final
  prompt — useful for comparing both flows with the same question.

## Isolated retrieval

To inspect the search without calling the chat model:

```bash
python -m app.retrieve "What is the SLA for P1 incidents on the Enterprise plan?"
python -m app.retrieve "What is the SLA for P1?" --top-k 5 --doc-type sla --plan all
```

Accepts `--top-k` and metadata filters (`--tenant`, `--product`, `--plan`,
`--doc-type`, `--status`). For each result it prints the score, `chunk_id`, file,
title, section, plan, type, version, status, and a content excerpt. Useful for checking
whether the right context is being retrieved and for observing the effect of filters — the
same question with a wrong `--doc-type` shows, in practice, the exclusionary filter
hiding the answer.

## Comparison utilities

- `python -m app.chat` — chat **without RAG**: sends the question directly to the model, with
  streaming. Baseline for comparing against RAG answers.
- `python -m app.context_chat [file.md]` — chat with **one whole document in
  the prompt** (no embeddings or retrieval). Works for small documents and shows the
  limit that RAG solves: many documents, token cost, and selective search.

## Knowledge base

The documents live in `knowledge_base/`: eight Markdown files in Portuguese about
FCAI, covering company information (`company`), product overview (`product`),
commercial and billing policies (`policy`), support SLA (`sla`), and one document
per plan — Starter, Pro, and Enterprise (`plan`).

Every document has YAML front matter with the required metadata. `plan: all` marks
documents valid for any plan — the plan filter uses `plan IN [plan, "all"]`
so they are never excluded.

### Adding documents

1. Create the `.md` in `knowledge_base/` with complete front matter.
2. If the document introduces a new `doc_type` or `plan`, update the `DocType`/`Plan`
   `Literal`s **and** the catalog in `PLANNER_SYSTEM_PROMPT`
   (`app/query_planner.py`) — the startup validation points exactly to this if you
   forget.
3. Regenerate and reindex: `python -m app.ingest && python -m app.index` — only the
   new/changed document gets indexed (see **Incremental indexing**).

## Possible uses

- **Internal support assistant** for a company or product's documentation —
  swap the documents in `knowledge_base/`, adjust the metadata and `SAFE_FILTERS`.
- **RAG experimentation bench** — each module runs in isolation (retrieval without an LLM,
  chat without RAG, whole document in the prompt, full RAG), which lets you compare
  approaches and measure the effect of each piece (context header, filters, query
  planner) with the debug flags.
- **Base for future work** — hybrid search (BM25), a frontend, conversation history, and
  streaming responses are natural extensions on top of this structure; none is
  implemented yet.

## Structure

```
app/
  config.py        # loads and validates environment variables
  db.py            # Postgres connection and pgvector extension
  main.py          # environment validation script
  chat.py          # chat without RAG (baseline)
  context_chat.py  # chat with one whole document in the prompt (no RAG)
  ingest.py        # reads, validates, and generates chunks from knowledge_base (with document_hash)
  index.py         # indexes into pgvector only what changed (new/changed/removed)
  manifest.py      # document hashing and index_manifest.json read/write
  retrieve.py      # isolated pgvector search, with filters (no RAG answer)
  query_planner.py # plans the search: understands the question, builds the filters, and searches
  rerank.py        # selects which retrieved chunks enter the final prompt
  rag_pipeline.py  # the full RAG pipeline, shared by the terminal and the API
  rag_chat.py      # the terminal chat, on top of the pipeline
  api.py           # the HTTP API (FastAPI), on top of the pipeline
knowledge_base/    # Markdown documents with metadata front matter
test.http          # ready-made requests for the VS Code REST Client extension
docker-compose.yml
requirements.txt
.env.example
```
