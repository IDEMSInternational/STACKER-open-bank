# Metadata — Calculus-Refresher/CR_Int_16/CR-Int-16-trigonometric-5/CR-Int-16-trigonometric-5.xml

## Entry 1 — open bank seed

- **Source:** STACK question library, `samplequestions/stacklibrary/Calculus-Refresher/CR_Int_16/CR-Int-16-trigonometric-5.xml`, STACK commit f0a8aa51 2026-10-14.
- **Title:** CR-Int-16-trigonometric-5
- **Licence:** CC BY-SA 4.0, by STACK's authors.
- **Changed:** written out import-safe; plan written by code, with the plan reader's words.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-26)

- **Changed:** The input's model answer int(q,v) is now int(q,v)+c; the plan's right answer to match.
- **Why:** The Int test wants the constant of integration, so the answer shown as correct got 0 (Result-0-F).
- **Checked:** tools/check_open_bank.py before: grading problem (the model answer gets 0 on every variant); after: a warning only: the coefficient check reads the -1 before dt, a false warning of the check.

## Entry 3 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 5 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
