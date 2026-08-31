# 04 — Client Identity from Filenames

## The fact

Each file is named "Firstname Lastname" — the client's name. Unlike the directory
structure, this convention **is** followed.

## What this buys us

The filename is a reliable, high-confidence anchor for the **client** dimension of
case identity. It is the strongest signal we have, and it is free: no OCR, no model,
just a filename parse. Deterministic, auditable, cheap.

## What it does NOT buy us

A case is not just a client. The same client can have multiple matters — a divorce,
an immigration file, a contract dispute. "John Smith" in the filename tells us *who*,
not *which matter*.

So case identity decomposes cleanly into two anchors:

| Dimension | Source | Confidence | Cost |
|-----------|--------|------------|------|
| **Client** | filename | high, deterministic | free |
| **Matter** | content | model-inferred | OCR + embedding |

## The two-anchor model

1. **Filename → client.** Parse "Firstname Lastname", normalize, match against a
   `Client` registry. Deterministic and auditable.
2. **Content → matter.** Within a client, cluster documents by shared matter signals:
   opposing party, dates, case type, matter number (if present), statutes.

## The client registry

We maintain a first-class `Client` entity. Filename parsing *proposes* a client; a
human confirms or merges ("John Smith" vs "John A. Smith" vs "Jon Smith" are the same
person). The merge is itself an audited artifact — same trust loop as every other
inference.

## Why this matters for the architecture

The filename anchor means we do **not** need to solve full content-clustering to get
the client right. We get the client for free and spend the model budget only on the
matter dimension. This shrinks the hard problem by half.

## Open questions (for Lark)

1. Does the filename ever contain more than first/last name — a date, a matter type,
   a case number?
2. Does the same client ever have multiple simultaneous matters? (Determines whether
   client-only clustering is ever safe, or whether matter disambiguation is always
   required.)
