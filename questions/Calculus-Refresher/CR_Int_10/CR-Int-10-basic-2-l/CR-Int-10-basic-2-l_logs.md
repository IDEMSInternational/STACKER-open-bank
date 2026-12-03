# Metadata — Calculus-Refresher/CR_Int_10/CR-Int-10-basic-2-l/CR-Int-10-basic-2-l.xml

## Entry 1 — open bank seed

- **Source:** STACK question library, `samplequestions/stacklibrary/Calculus-Refresher/CR_Int_10/CR-Int-10-basic-2-l.xml`, STACK commit f0a8aa51 2026-10-14.
- **Title:** CR-Int-10-basic-2.l
- **Licence:** CC BY-SA 4.0, by STACK's authors.
- **Changed:** written out import-safe; plan written by code, with the plan reader's words.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-26)

- **Changed:** The input's model answer -int(p,v)+c is now ta1 (int(p,v)+c); the worked solution's last line {@-int(p,v)@} is now {@int(p,v)@}; the plan's right answer to match.
- **Why:** rdm is negative and Maxima writes cos(rdm*x) as cos(k*x), k=-rdm, so the integral is sin(k*x)/k+c; the minus sign gave its opposite, which the tree marks 0, and the worked solution's two lines disagreed.
- **Checked:** tools/check_open_bank.py before: grading problem (the model answer gets 0, Result-2-F, on every variant); after: clean.

## Entry 3 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 4 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
