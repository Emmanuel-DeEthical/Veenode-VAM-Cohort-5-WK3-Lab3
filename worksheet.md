# Week 3 · Lab 3: Review a Query Repair

Learner name: Emmanuel Afunanya
Date: 2026-12-30

## Trace data into the database call

Evidence file and row ID: query_review.txt (BEFORE and AFTER blocks)
Observation: The old code builds SQL by concatenating the user-supplied `title` variable directly into the query string: `"SELECT id, title FROM lessons WHERE title = '" + title + "'"`. The repaired code uses `?` as SQLite's value placeholder.
Interpretation: String concatenation allows a quote in `title` to alter SQL parsing, whereas `?` separates query structure from data.
Uncertainty: Whether other database drivers or queries in the broader app use different placeholder syntax.
Recommended action and owner: Review all remaining SQL lookups in the codebase to ensure parameterised queries are used consistently (Backend Engineering).

- What variable holds the user-supplied value?
  My answer and reasoning: `title`, explicitly stated in query_review.txt as supplied by a user.
- What placeholder does this SQLite example use?
  My answer and reasoning: `?`, which query_review.txt identifies as SQLite's value placeholder.

## Explain the repaired call

Evidence file and row ID: query_review.txt (AFTER block) and review_notes.txt
Observation: The repaired call executes `cursor.execute(query, (title,))`. The trailing comma creates a one-item tuple. The finding reference is FIND-503 and the repair ticket is FIX-503.
Interpretation: Binding `title` as a single parameter ensures SQLite treats it strictly as a value rather than executable SQL syntax.
Uncertainty: Confirm that generic error handling is enforced at the API layer so SQL diagnostics only go to restricted server logs.
Recommended action and owner: Track the repair under FIX-503 and verify parameter binding and logging policy compliance (Backend Engineering / AppSec).

- How many values are in (title,)?
  My answer and reasoning: 1 (one). query_review.txt explains that the comma in `(title,)` makes a one-item tuple.
- What is the repair ticket ID?
  My answer and reasoning: FIX-503, listed in review_notes.txt.

## Interpret the regression evidence

Evidence file and row ID: tests.csv (rows T01–T03)
Observation: T01 (ordinary existing title) returned one row before and after; T02 (title containing a single quote) changed from syntax error to one matching row; T03 (unknown title) returned no rows before and after. All three after_result values match expected_after.
Interpretation: Parameter binding fixes quote handling (T02) without breaking normal lookups (T01) or missing-record behaviour (T03).
Uncertainty: The saved tests cover only three synthetic cases, not complex edge cases or load behaviour.
Recommended action and owner: Keep T01, T02, and T03 in automated regression tests and add further input-handling checks as needed (QA / Engineering).

- Which test covers a title containing a single quote?
  My answer and reasoning: T02 ("Title containing a single quote" in tests.csv).
- How many supplied after-results match their expected results?
  My answer and reasoning: 3 (all three: T01, T02, and T03 match their expected_after values).

## Report without overstating the finding

Evidence file and row ID: review_notes.txt
Observation: review_notes.txt states that the evidence only covers query construction and three saved tests—it does not prove database extraction—and that binding values does not automatically enforce authentication or authorisation. Users should receive generic errors while diagnostic details go to restricted server logs.
Interpretation: Reporting must stay grounded in the supplied evidence without exaggerating impact or assuming parameterisation solves access control.
Uncertainty: Whether separate authentication and authorisation controls are verified for the lessons lookup endpoint.
Recommended action and owner: Report FIND-503 accurately as a query-construction issue fixed under FIX-503, and verify auth/authz controls separately (Security / AppSec).

- Do these records prove that an attacker extracted the database? Answer yes or no.
  My answer and reasoning: No. review_notes.txt explicitly states the evidence does not demonstrate that an attacker extracted a database.
- Does binding values automatically enforce authorisation? Answer yes or no.
  My answer and reasoning: No. review_notes.txt explicitly notes that binding values does not automatically enforce authentication or authorisation.