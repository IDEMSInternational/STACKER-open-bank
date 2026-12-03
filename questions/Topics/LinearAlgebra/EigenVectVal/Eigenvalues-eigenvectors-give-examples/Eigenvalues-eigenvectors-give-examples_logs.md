# Metadata — Topics/LinearAlgebra/EigenVectVal/Eigenvalues-eigenvectors-give-examples/Eigenvalues-eigenvectors-give-examples.xml

## Entry 1 — open bank seed

- **Source:** STACK question library, `samplequestions/stacklibrary/Topics/LinearAlgebra/EigenVectVal/Eigenvalues-eigenvectors-give-examples.xml`, STACK commit f0a8aa51 2026-10-14.
- **Title:** Eigenvalues and eigenvectors - give examples
- **Licence:** CC BY-SA 4.0, by STACK's authors.
- **Changed:** written out import-safe; plan written by code, with the plan reader's words.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-28)

- **Changed:** prt6's nodes reordered so its root (node 1) is listed first; nothing else changed
- **Why:** Moodle starts a tree at the root its graph names, the STACK-API at the first node listed, so the same answer was graded differently in the two
- **Checked:** tools/check_open_bank.py before: grading problems (prt6 started at the wrong node); after: our house rules only (a matrix cell taking a letter).

## Entry 3 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 4 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
