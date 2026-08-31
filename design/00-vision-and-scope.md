# JurisAI v1.0 — Vision & Scope

**Status:** Draft — for discussion with Lark
**Date:** 2026-08-31
**Author:** Skye Laflamme

---

## 1. What this is

JurisAI v1.0 is a self-hosted, open-source legal document intelligence system.
It ingests a law firm's case files (including scanned PDFs), builds a searchable,
graph-structured, auditable knowledge base from them, and answers questions with
**citations to the source documents** — every answer traceable, every claim
verifiable.

The product is not the AI. The product is **trust**: an AI whose output a lawyer
can stand behind because every statement points to the page it came from.

## 2. The one-sentence customer

> Katya's firm can ask a question and get a cited answer, on a box they own,
> for a price they can afford.

Everything in v1.0 serves that sentence. Anything that doesn't serve it is
deferred.

## 3. What we learned from the prototype (the answer key)

The prototype (`blackraven`, `jurisai`, `jurisai-crm`) proved the *algorithms*:

- OCR of scanned documents (Tesseract + pdf2image) — works
- Entity extraction (spaCy) — works
- Knowledge graph construction (NetworkX) — works
- Semantic search (FAISS) — works
- Contradiction detection (NLI / LLM) — works
- Summarization — works

It did **not** prove the *architecture*. The prototype's debts:

1. **Three repos, one product.** Engine, pipeline, and UI never integrated.
2. **No data layer.** Cases as JSON files, a gpickle graph, a FAISS index dumped
   on disk. No database, no multitenancy, no audit trail in the schema.
3. **No last mile.** Ingestion never handled the messy reality: folder
   structures, naming conventions, scanned docs with no text layer, mixed
   formats.
4. **Hardcoded models.** `deepseek-r1:14b` baked into config; no abstraction.

The prototype is now two things: the **spec** (what must work) and the **test
oracle** (run v1.0 against *Frank v. Martin* and confirm we didn't lose the
magic).

## 4. What v1.0 is (scope in)

- **Ingest** — upload/point at a case's documents; OCR scanned PDFs; extract
  text; chunk; embed; index.
- **Search** — semantic + keyword search across a case, with source citations.
- **Ask** — natural-language question → cited answer grounded in the documents.
- **Contradiction check** — flag statements that conflict with the evidence,
  with the evidence shown.
- **Audit trail** — every answer, every entity, every contradiction carries its
  provenance. First-class, in the schema, not a UI string.
- **Multitenancy** — cases, users, roles, isolation. Multiple people per firm.
- **Model-agnostic LLM layer** — Ollama now (H100 runs 235B locally), swappable
  later.

## 5. What v1.0 is NOT (scope out — layer two and three)

- The React Flow workflow studio (from `jurisai-crm`) — layer two.
- Interactive graph visualization UI — layer two.
- CRM / client management — layer three.
- Multi-firm SaaS, billing, marketplace — later.
- Fine-tuned legal models — later; start with strong general models + good
  retrieval.

**Discipline:** v1.0 is *smaller in features than the prototype, but correct in
architecture.* Ship the minimum that serves Katya. Resist scope creep.

## 6. The stack (proposed, to confirm)

- **Language:** Python 3.11 (see note — current env is 3.14, too new)
- **API:** FastAPI (async, typed, modern) — not Flask
- **Frontend:** a clean, minimal web UI (framework TBD — keep it simple)
- **Metadata DB:** PostgreSQL (or SQLite for the very first pilot, then PG)
- **Vector store:** pgvector or Qdrant (TBD)
- **Graph store:** Neo4j (or NetworkX-in-PG for pilot)
- **Document store:** filesystem + object storage abstraction
- **LLM layer:** Ollama (local), model-agnostic adapter
- **Embeddings:** a local embedding model (e.g. nomic-embed-text) via Ollama
- **OCR:** Tesseract + pdf2image (proven in prototype)

## 7. The first step is not code

The first step is the **spec**: data model, API surface, module boundaries,
audit-trail schema. The prototype never had one, which is why it became three
repos. We write down what the thing *is*, then build to it.

Next document: `01-data-model.md` — what a Case, Document, Entity, Contradiction,
and AuditRecord are.
