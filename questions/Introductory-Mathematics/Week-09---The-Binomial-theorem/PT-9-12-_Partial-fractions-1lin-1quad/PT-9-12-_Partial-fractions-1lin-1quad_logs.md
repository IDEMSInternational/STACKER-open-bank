# Metadata — Introductory-Mathematics/Week-09---The-Binomial-theorem/PT-9-12-_Partial-fractions-1lin-1quad/PT-9-12-_Partial-fractions-1lin-1quad.xml

## Entry 1 — open bank seed

- **Source:** STACK question library, `samplequestions/stacklibrary/Introductory-Mathematics/Week-09---The-Binomial-theorem/PT-9-12-(Partial-fractions-1lin-1quad).xml`, STACK commit f0a8aa51 2026-10-14.
- **Title:** PT.9.12 (Partial fractions 1lin 1quad)
- **Licence:** CC BY-SA 4.0, by STACK's authors.
- **Changed:** written out import-safe; plan written by code, with the plan reader's words.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-26)

- **Changed:** prt3's two nodes swap names: the check of the values in the decomposition, `ev(ans1,ans3)` (full marks), is node 0, and the follow-through check against the solution of the student's own equations (half marks) is node 1, reached when the first is false. Links and answer notes are unchanged.
- **Why:** the engine starts a tree from node 0, so the follow-through node came first and gave half marks to the right values: the model answers got 0.5, and STACK's own test cases failed. The author meant the full check as the root (it points to node 0).
- **Checked:** tools/check_open_bank.py before: grading problem (model answers 0.5 on prt3; the question's own tests failed); after: clean, its own tests pass.

## Entry 3 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 3 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
