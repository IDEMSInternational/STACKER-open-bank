# Metadata — Introductory-Mathematics/Week-09---The-Binomial-theorem/PT-9-8-_Expand-up-to-nth-term/PT-9-8-_Expand-up-to-nth-term.xml

## Entry 1 — open bank seed

- **Source:** STACK question library, `samplequestions/stacklibrary/Introductory-Mathematics/Week-09---The-Binomial-theorem/PT-9-8-(Expand-up-to-nth-term).xml`, STACK commit f0a8aa51 2026-10-14.
- **Title:** PT.9.8 (Expand up to nth term)
- **Licence:** CC BY-SA 4.0, by STACK's authors.
- **Changed:** written out import-safe; plan written by code, with the plan reader's words.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-26)

- **Changed:** the product's terms are read from the two polynomials, `p3: expand(ta1*ta2)`, its first three terms `p3_s` and the next term `ta3: coeff(p3,v,3)*v^3`, in place of a Taylor series of the product.
- **Why:** taylor() of the product came out holding a Maxima internal, `nonegative_lp`, so the model answer for the next term was refused by the input itself (a forbidden name) and prt3 never ran; the same series gave the "begins with" shown in the question text.
- **Checked:** tools/check_open_bank.py before: grading problem (model answer refused by its input); after: clean.

## Entry 3 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 4 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
