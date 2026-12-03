# Metadata — Topics/Functions/Domain_2/Domain_2.xml

## Entry 1 — open bank seed

- **Source:** STACK question library, `samplequestions/stacklibrary/Topics/Functions/Domain_2.xml`, STACK commit f0a8aa51 2026-10-14.
- **Title:** Domain_2
- **Licence:** CC BY-SA 4.0, by STACK's authors.
- **Changed:** written out import-safe; plan written by code, with the plan reader's words.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-26)

- **Changed:** the input's model answer `answer1`, a name the question never defines, is now `ta1`, the inequalities the PRT compares with; the plan's right answer says what they are.
- **Why:** students were shown "answer1" as the right answer, and it got 0 marks itself.
- **Checked:** tools/check_open_bank.py before: grading problem (model answer 0 marks on every variant); after: clean.

## Entry 3 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 4 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
