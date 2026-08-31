# 03 — Ingestion & Case Detection

## The problem

The firm's directory structure follows a naming convention that nobody follows. We
therefore **cannot** derive "which case does this document belong to" from where it
sits on disk. Case identity must be *inferred*, and that inference must itself be
audited.

## The strategy: propose, then confirm

1. **Folder structure is a weak prior, not ground truth.** Files that sit near each
   other are *probably* related. Use it as a hint, never as the answer.

2. **Content is the strong signal.** Shared client names, case numbers, opposing
   parties, dates, statutes. Fourteen documents mentioning the same client and the
   same matter are one case, no matter where they sit on disk.

3. **We propose, the human confirms.** JurisAI clusters documents into proposed cases
   with a confidence score. The lawyer confirms or re-assigns.

4. **The assignment is an audited artifact.** "Document X assigned to Case Y by
   clustering v1.2 at 0.87 confidence, confirmed by [user] on [date]." The trust loop
   applies to our own inferences, not just the AI's answers.

## We don't fight the mess; we make it legible

The visualization shows the *actual* folder tree faithfully — the mess as it really
is — and layers the *logical* case structure on top. The lawyer sees both: "here are
your real files, and here is what they actually mean."

## The two anchors (refined in 04)

- **Client** ← filename ("Firstname Lastname"), deterministic and free.
- **Matter** ← content (opposing party, dates, case type, matter number).

See `04-client-identity-from-filenames.md` for the filename anchor in detail.

## Incremental indexing

Each file's SHA-256 is its identity. Hash unchanged → skip. Hash changed → re-index,
old chunks versioned out. The index is a *cache of the truth*; the hash tells us when
it is stale. OCR (JPG/TIFF, scanned PDFs) runs async and is cached and versioned like
everything else — each file OCR'd exactly once.
