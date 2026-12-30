# Veenode-VAM-Cohort-5-WK3-Lab3 — Review a Query Repair

Offline evidence review notes for **Week 3 · Lab 3: Review a Query Repair** in **VAM-Cohort-5**.

> **Ethics & Safety Notice:** All organisations, people, accounts, and events are fictional. No live testing or external requests were made.

## Finding & Repair Summary

* **Finding / Ticket:** `FIND-503` / `FIX-503`
* **User-Supplied Variable:** `title`
* **Vulnerable Pattern (`BEFORE`):** String concatenation (`"SELECT id, title FROM lessons WHERE title = '" + title + "'"`)
* **Repaired Pattern (`AFTER`):** Parameterised SQLite query using `?` placeholder and one-item tuple `(title,)`
* **Logging Policy:** Users receive a generic error; diagnostic details go to restricted server logs.

## Regression Evidence (`tests.csv`)

| ID | Input Description | Before | After | Expected |
| --- | --- | --- | --- | --- |
| `T01` | Ordinary existing title | one row | one row | one row |
| `T02` | Title containing a single quote | syntax error | one matching row | one matching row |
| `T03` | Unknown title | no rows | no rows | no rows |

All **3/3** supplied `after_result` values match `expected_after`.

## Reporting Limits

* **Database extraction proven?** **No** — the evidence only demonstrates query construction and three saved tests.
* **Authorisation automatically enforced?** **No** — parameter binding does not replace authentication or authorisation checks.

## Evidence & Proof

![Week 3 Lab 3 Completion Proof](evidence/proof-80-80.png)

* **Evidence Folder:** `evidence/proof-80-80.png`

## Repository Contents

* `README.md` — Lab summary, query repair review, regression table, and completion proof.
* `worksheet.md` — Completed lab worksheet and structured reasoning notes.
* `evidence/proof-80-80.png` — Lab completion screenshot.

*Note: The remaining offline starter files (`README.txt`, `query_review.txt`, `review_notes.txt`, `tests.csv`, `SHA256SUMS.txt`) were kept local and not committed to this repository.*