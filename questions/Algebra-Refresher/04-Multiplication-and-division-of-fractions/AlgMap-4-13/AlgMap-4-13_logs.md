# Metadata — Algebra-Refresher/04-Multiplication-and-division-of-fractions/AlgMap-4-13/AlgMap-4-13.xml

## Entry 1 — open bank seed

- **Source:** STACK question library, `samplequestions/stacklibrary/Algebra-Refresher/04-Multiplication-and-division-of-fractions/AlgMap-4-13.xml`, STACK commit f0a8aa51 2026-10-14.
- **Title:** AlgMap-4.13
- **Licence:** CC BY-SA 4.0, by STACK's authors.
- **Changed:** written out import-safe; plan written by code, with the plan reader's words.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-26)

- **Changed:** the input's model answer `((A*x+B)*(x+1)+C)/x+1` is now `ta`, the variable the PRT already compares with; the plan's right answer reads `/(x+1)`.
- **Why:** the model answer divided by x and then added 1: students were shown a wrong answer as the right one, and it got 0 marks itself on every variant.
- **Checked:** tools/check_open_bank.py before: grading problem (model answer 0 marks on every variant); after: passes, with one cosmetic warning (a `+1x` in the worked solution).
