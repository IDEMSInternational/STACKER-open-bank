# Metadata — Algebra-Refresher/14-Algebraic-fractions-involving-factorising/AlgMap-14-4/AlgMap-14-4.xml

## Entry 1 — open bank seed

- **Source:** STACK question library, `samplequestions/stacklibrary/Algebra-Refresher/14-Algebraic-fractions-involving-factorising/AlgMap-14-4.xml`, STACK commit f0a8aa51 2026-10-14.
- **Title:** AlgMap-14.4
- **Licence:** CC BY-SA 4.0, by STACK's authors.
- **Changed:** written out import-safe; plan written by code, with the plan reader's words.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-26)

- **Changed:** A node 2, AlgEquiv(ans, ta), now gives the full marks once the answer is in lowest terms (node 1 used to give them).
- **Why:** The tree never compared the answer with the right one: any single fraction in lowest terms got full marks, 1/(x+7) scored 1 on three variants (local engine, STACK 4.13).
- **Checked:** tools/check_open_bank.py before: flagged as a stray letter (the model answer times w got full marks), the sign of this; after: clean; 1/(x+7) now scores 0 on the same three variants.

## Entry 3 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 4 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
