# Metadata — Algebra-Refresher/15-Quadratic-equations/AlgMap-15-1/AlgMap-15-1.xml

## Entry 1 — open bank seed

- **Source:** STACK question library, `samplequestions/stacklibrary/Algebra-Refresher/15-Quadratic-equations/AlgMap-15-1.xml`, STACK commit f0a8aa51 2026-10-14.
- **Title:** AlgMap-15.1
- **Licence:** CC BY-SA 4.0, by STACK's authors.
- **Changed:** written out import-safe; plan written by code, with the plan reader's words.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-26)

- **Changed:** the factored-form input's model answer `(cf1*v+a)*(cf2*v+b)` is now `factor((cf1*v+a)*(cf2*v+b))`, as the question's own test already typed it; the plan says the factored form must be full, and what part 1 really checks.
- **Why:** STACK's FacForm test wants a common factor taken out of each bracket, so the model answer shown to students, e.g. (3t+3)(4t-6), got 0 marks on the factored part on most variants (6(t+1)(2t-3) gets 1).
- **Checked:** tools/check_open_bank.py before: grading problem (model answer 0 on the factored part); after: clean.

## Entry 3 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 5 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
