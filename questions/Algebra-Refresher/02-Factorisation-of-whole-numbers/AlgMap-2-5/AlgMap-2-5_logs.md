# Metadata — Algebra-Refresher/02-Factorisation-of-whole-numbers/AlgMap-2-5/AlgMap-2-5.xml

## Entry 1 — open bank seed

- **Source:** STACK question library, `samplequestions/stacklibrary/Algebra-Refresher/02-Factorisation-of-whole-numbers/AlgMap-2-5.xml`, STACK commit f0a8aa51 2026-10-14.
- **Title:** AlgMap-2.5
- **Licence:** CC BY-SA 4.0, by STACK's authors.
- **Changed:** written out import-safe; plan written by code, with the plan reader's words.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-26)

- **Changed:** prt1 now checks the value first: node 0 AlgEquiv(ans, ta), then node 1 LowestTerms gives full marks, or 0 with the feedback it already had (equivalent, but not in the correct form).
- **Why:** LowestTerms checks only the form, so any fraction in lowest terms got full marks: 1/7 scored 1 on three variants (checked on the local engine, STACK 4.13).
- **Checked:** tools/check_open_bank.py before: flagged as a stray letter (the model answer times w got full marks), the sign of this; after: clean; 1/7 now scores 0 on the same three variants.

## Entry 3 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 5 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
