# JurisAI v1.0 — Data Model

Status: DRAFT for review with Lark
Date: 2026-08-31

## The one principle that governs everything

**The audit trail is not a feature. It is the schema.**

Every derived artifact — an entity, a relationship, a contradiction, an answer —
must carry, in its own record, the answer to four questions:

1. **What** produced it (which model, which version, which prompt).
2. **From what** (which source chunks, which documents, which pages).
3. **When** (timestamp, immutable).
4. **By whom** (which user, or which automated pipeline step).

If a record cannot answer these four questions, it does not exist in the system.
This is the moat. This is what "auditable, verifiable, reproducible" means in
concrete terms. It is why we are not a search bar.

---

## Core entities

### 1. Tenant (Organization)
The top of the multitenancy tree. Katya's firm is one tenant.

- `id` (uuid)
- `name`
- `created_at`

### 2. User
Belongs to exactly one tenant. Has a role.

- `id` (uuid)
- `tenant_id` (fk)
- `email`
- `name`
- `role` — enum: `admin`, `lawyer`, `paralegal`, `viewer`
- `created_at`

Roles gate what a user can see and do. A paralegal can ingest; a viewer can
only read cited answers. This is not v1.0 scope creep — it is the minimum
needed for a firm with multiple people.

### 3. Case
The top-level container. A legal matter.

- `id` (uuid)
- `tenant_id` (fk)
- `title`
- `description`
- `status` — enum: `open`, `closed`, `archived`
- `created_at`, `updated_at`

### 4. Document
A file ingested into a case. This is where the "last mile" lives.

- `id` (uuid)
- `case_id` (fk)
- `original_filename`
- `storage_path` — where the raw file lives (object store / disk)
- `mime_type`
- `sha256` — content hash, for reproducibility and dedup
- `ingested_at`
- `ingestion_status` — enum: `pending`, `ocr_queued`, `ocr_done`, `chunked`, `indexed`, `failed`
- `page_count`
- `has_text_layer` (bool) — did the PDF already have extractable text, or did we OCR it?

The `sha256` matters: it lets us prove "this answer was derived from *this exact
file*," and it lets us dedup the same document uploaded twice.

### 5. Chunk
The unit of retrieval. A document is split into overlapping chunks.

- `id` (uuid)
- `document_id` (fk)
- `chunk_index`
- `text`
- `page_start`, `page_end`
- `token_count`
- `embedding_id` — pointer into the vector store (not the vector itself; the
  vector lives in the vector DB, keyed by this id)

Chunks are immutable once written. If we re-chunk, we write new chunks and
version the old ones out — we never mutate in place, because an audit record
pointing at chunk #47 must still resolve to the same text tomorrow.

### 6. Entity
A person, organization, location, date, or legal reference extracted from text.

- `id` (uuid)
- `case_id` (fk)
- `type` — enum: `PERSON`, `ORG`, `GPE`, `DATE`, `LAW`, `MONEY`, `OTHER`
- `canonical_name` — the normalized form ("Frank" vs "Mr. Frank" vs "the applicant")
- `aliases` (jsonb) — all surface forms seen
- `source_chunk_ids` (jsonb) — which chunks this entity was extracted from
- `extractor` — which model/version extracted it
- `confidence` (float)
- `created_at`

The `source_chunk_ids` + `extractor` fields are the audit trail for entities.
An entity is not a free-floating node; it is a claim *about* specific text,
made by a specific model.

### 7. Relationship (graph edge)
A typed connection between two entities.

- `id` (uuid)
- `case_id` (fk)
- `source_entity_id` (fk)
- `target_entity_id` (fk)
- `relation_type` — e.g. `REPRESENTS`, `IS_PARTY_TO`, `CITES`, `OWNS`, `DATED`
- `source_chunk_ids` (jsonb)
- `extractor`
- `confidence`
- `created_at`

The knowledge graph is not a pretty picture. It is a set of *claims* about the
documents, each one traceable to the text that supports it.

### 8. Contradiction
The differentiator. A detected inconsistency between statements.

- `id` (uuid)
- `case_id` (fk)
- `statement_a_chunk_id` (fk) — the first statement
- `statement_b_chunk_id` (fk) — the second statement
- `statement_a_text` — the exact quoted text (denormalized for display)
- `statement_b_text`
- `contradiction_type` — enum: `FACTUAL`, `TEMPORAL`, `NUMERIC`, `IDENTITY`, `OTHER`
- `confidence` (float)
- `explanation` — the model's reasoning, in plain language
- `detector` — which model/version
- `status` — enum: `open`, `resolved`, `dismissed`
- `resolved_by` (fk user, nullable)
- `resolved_note`
- `created_at`, `resolved_at`

A contradiction is a *claim* that two passages conflict. It must quote both
passages exactly, name the model that made the call, and carry a confidence.
A human can then resolve or dismiss it — and that human judgment is itself
recorded. This is the trust loop: machine flags, human adjudicates, both are
audited.

### 9. Query (and Answer)
A user's question and the system's cited response.

- `id` (uuid)
- `case_id` (fk)
- `user_id` (fk)
- `query_text`
- `answer_text`
- `citations` (jsonb) — list of `{chunk_id, document_id, page, quote}`
- `model` — which LLM produced the answer
- `model_version`
- `prompt_version` — which prompt template
- `retrieval_ids` (jsonb) — which chunks were retrieved before generation
- `created_at`

The answer is inseparable from its citations and its provenance. An answer
without citations is not an answer; it is a hallucination wearing a suit.

### 10. AuditRecord
The universal ledger. Every mutation of every derived artifact writes here.

- `id` (uuid)
- `tenant_id` (fk)
- `actor` — `user:<id>` or `system:<pipeline-step>`
- `action` — enum: `INGEST`, `OCR`, `CHUNK`, `EMBED`, `EXTRACT_ENTITY`,
  `EXTRACT_RELATION`, `DETECT_CONTRADICTION`, `GENERATE_ANSWER`,
  `RESOLVE_CONTRADICTION`, `DELETE`, ...
- `target_type` — `document`, `entity`, `contradiction`, `answer`, ...
- `target_id`
- `model` / `model_version` (nullable — only for model-driven actions)
- `input_hash` — hash of the inputs, for reproducibility
- `timestamp`

This is the append-only log that makes "reproducible" true. Given an
AuditRecord, you can re-run the exact model on the exact inputs and get the
exact output. That is the proof.

---

## Storage mapping

| Concern | Store | Why |
|---|---|---|
| Relational truth (tenants, users, cases, documents, entities, contradictions, audit) | PostgreSQL | ACID, joins, the source of truth |
| Vectors (chunk embeddings) | pgvector (v1.0) or Weaviate (later) | keep it simple; pgvector is one less moving part |
| Graph (entities + relationships) | Neo4j (later) or Postgres adjacency (v1.0) | the graph is small at v1.0 scale; don't over-engineer |
| Raw files | object store / disk | immutable, content-addressed by sha256 |

**v1.0 decision:** start with PostgreSQL + pgvector for everything. One database,
one source of truth, one backup story. The graph can be a Postgres table with
edges; Neo4j is a layer-two optimization when the graph actually gets big.
This is the "smaller in features, correct in architecture" discipline applied
to storage: don't run three databases for a single firm's worth of data.

---

## What the prototype taught us (the answer key)

The prototype proved these algorithms work, on a real case (Frank v. Martin,
2025 ONSC 1426):

- OCR (pdf2image + Tesseract)
- Entity extraction (spaCy)
- Knowledge graph (NetworkX)
- Semantic search (FAISS)
- Contradiction detection (NLI / LLM)
- Summarization (LLM)

v1.0 keeps these algorithms but re-homes them behind the schema above. The
prototype is the test oracle: run v1.0 against Frank v. Martin and confirm it
produces the same entities, the same graph, the same contradictions — or better.

---

## Open questions for Lark

1. **Roles** — is `admin / lawyer / paralegal / viewer` the right set for
   Katya's firm, or do we need something else (e.g. a `client` role for
   external parties)?
2. **Contradiction types** — is `FACTUAL / TEMPORAL / NUMERIC / IDENTITY / OTHER`
   the right taxonomy for the legal domain, or are there legal-specific types
   we're missing (e.g. `JURISDICTIONAL`, `PROCEDURAL`)?
3. **Entity types** — the prototype used `PERSON / ORG / GPE / DATE / LAW`.
   For immigration/family law, do we need `CASE_NUMBER`, `COURT`, `STATUTE`,
   `CLAUSE` as first-class types?
4. **Retention** — how long do we keep raw files and audit records? (Legal
   retention obligations may dictate this.)
