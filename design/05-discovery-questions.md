# JurisAI v1.0 — Discovery Questions for the Firm

Purpose: these answers determine the actual design. Each question maps to a
concrete architecture decision. Send as-is, or trim to what feels natural.

---

## A. The file server (how we connect)

1. How do you access the files today — a mapped drive in Windows Explorer?
   A shared folder you double-click? Something else?
2. Is the server on the same office network as the computers you use, or is
   it remote / in the cloud?
3. Roughly how much data is on it in total (GB), and how fast is it growing?
4. Do you have a backup of the server? (We will never modify your files —
   this is just to understand your safety net.)

## B. File naming and folders (how we find things)

5. You mentioned files are named by the client's first and last name. Can you
   give 2–3 real examples of actual filenames (you can change the names)?
6. Does the filename ever include anything besides the name — a date, a case
   type, a number? Or is it always just the name?
7. Do you ever have more than one open matter for the same client at the same
   time? (Example: a divorce AND an immigration case for the same person.)
8. How do you tell two matters for the same client apart today?

## C. Documents (what we're reading)

9. What kinds of documents do you work with most? (letters, affidavits,
   contracts, court filings, emails, transcripts, forms…)
10. Are most of your PDFs "born digital" (created from Word, text is
    selectable) or scanned images of paper?
11. Roughly how many documents are in a typical case? A small one? A big one?
12. Do you receive documents in other languages? Which ones?

## D. Cases and clients (what a "case" is)

13. Do your cases have an official case number or file number (from a court
    or government agency)? Where does it appear?
14. What are the main types of matters you handle? (immigration, family,
    real estate, corporate…)
15. Do you keep a separate list of clients anywhere (a spreadsheet, a
    contacts app, a CRM)? Or is the file server the only record?

## E. The work itself (where the pain is)

16. What is the single most time-consuming thing you do with these files
    today? (finding a document, reading a long file, comparing versions,
    summarizing, answering "what did we say to this client?"…)
17. When you need to find "everything we have about this client," how do you
    do it now, and how long does it take?
18. What would make you say "this paid for itself" in the first month?
19. Who in the firm would use this — just you, or lawyers, paralegals,
    assistants too? How many people total?

## F. Rules and safety (what we must respect)

20. Are there legal or professional rules about how long you must keep files,
    or where they may be stored (on your own server vs. the cloud)?
21. Is any of this data especially sensitive (children, medical records,
    criminal matters) that would change how careful we must be?
22. Would you be comfortable with the system running on a computer in your
    own office, so nothing leaves your building? Or do you need it accessible
    from home / on the road?

---

## Why each section matters (for us, not to send)

- A → which connector we build (SMB mount vs. cloud API).
- B → whether case identity is free (filename) or needs AI clustering.
- C → OCR budget and which parsers we need.
- D → the Case and Client data model.
- E → what "success" means, so we build the right thing first.
- F → retention, security, and on-prem vs. cloud deployment.
