# 02 — File Server, Ingestion, and the Case-File Lens

## The governing principle

**The file server is the source of truth. JurisAI is a read-only intelligence layer on top of it.**

We never move, rename, or modify the firm's files. We index them *in place* and layer
intelligence over the structure the firm already has. This is the single decision that
makes the product adoptable: the firm does not change how it works. It keeps its folders,
its naming, its habits. JurisAI just makes the files *legible*.

The prototype got this wrong. It required manual upload into a silo. Real firms will not
do that. They already have a file server. We connect to it.

## 1. FileSource — the connector abstraction

A `FileSource` is a mountable root that JurisAI can crawl. v1.0 ships one concrete
implementation; the abstraction exists so we can add more without re-architecting.

- **v1.0: SMB / NFS network share** (the local file server Katya's firm almost certainly has).
  Mounted read-only. This is the boring, correct first target.
- **Layer 2: cloud connectors** — OneDrive, SharePoint, Google Drive, Dropbox.
  Same `FileSource` interface, different transport. Not v1.0.

Every `FileSource` answers the same questions:
- enumerate files (recursively)
- read a file's bytes
- stat a file (size, mtime, hash)
- watch for changes (poll or event)

## 2. The indexing pipeline

`crawl → extract → chunk → embed → index`

1. **Crawl** — walk the tree, discover files, compute a content hash (SHA-256).
2. **Extract** — text from native formats (PDF, DOCX, TXT); OCR for scans (Tesseract).
   The "last mile" — messy scans, no text layer, rotated pages — lives here.
3. **Chunk** — split into immutable chunks (see 01-data-model). Chunk boundaries are
   stable and versioned.
4. **Embed** — vectorize each chunk (model-agnostic; Ollama now, swappable later).
5. **Index** — write chunk + embedding + provenance into Postgres/pgvector.

## 3. Incremental indexing — the hash is the contract

We do **not** re-crawl everything on every run. Each file's SHA-256 is the identity.

- hash unchanged → skip (already indexed)
- hash changed → re-extract, re-chunk, re-embed; old chunks versioned out
- file deleted → mark chunks superseded, keep audit history

This is what makes a file server with thousands of documents tractable: the index is a
*cache of the truth*, and the hash tells us when the cache is stale.

## 4. Summarization

Two levels, both with full provenance (which model, which chunks, when):

- **Document summary** — one paragraph per document: what it is, who it involves, key dates.
- **Case summary** — synthesized across all documents in a case: parties, timeline, issues,
  open questions. This is the "read the whole file in five minutes" view.

Summaries are *derived artifacts* — they point back at their source chunks and are
regenerated when the underlying documents change.

## 5. Cross-referencing — the graph is a lens, not a store

"Cross-referencing relevant documents" is the knowledge graph, but framed as *navigation*:

- **Same entity** — this person appears in these 14 documents.
- **Same reference** — this statute / case number / court file number is cited here and here.
- **Contradiction** — this affidavit says X; this email says not-X (the contradiction engine).
- **Temporal** — these documents form a timeline of events.

The graph is derived from the index. It is never a separate silo. Every edge resolves
back to a chunk, which resolves back to a file on the server.

## 6. Visualization — the case-file lens

The UI is a *viewer* over the real file tree, not a replacement for it:

- **File tree** — the firm's actual folder structure, rendered faithfully.
- **Overlay** — each file shows: indexed? summarized? entities found? contradictions?
- **Graph view** — entities and relationships, click-through to the exact page/chunk.
- **Timeline view** — documents ordered by the dates they reference.
- **Contradiction map** — where documents disagree, with both passages quoted.

This is where the React Flow studio from `jurisai-crm` becomes real — but as a *lens*
over the file server, not a parallel universe of uploaded documents.

## Open questions for Lark (domain knowledge I don't have)

1. **What file server does Katya's firm actually use?** SMB/Windows share? NFS? A cloud
   drive? This determines the v1.0 connector.
2. **Read-only vs. write-back** — I strongly recommend read-only indexing (we never touch
   their files). Do you agree, or is there a workflow where JurisAI should write back
   (e.g. drop a summary PDF into the case folder)?
3. **File types** — PDF and DOCX are certain. Do they also have scanned images (JPG/TIFF),
   emails (.eml/.msg), or audio/video transcripts?
4. **Scale** — roughly how many documents / how many GB is a typical case? This sizes the
   index and the OCR budget.
