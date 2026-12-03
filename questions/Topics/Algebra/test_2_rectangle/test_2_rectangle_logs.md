# Metadata — Topics/Algebra/test_2_rectangle/test_2_rectangle.xml

## Entry 1 — open bank seed

- **Source:** STACK question library, `samplequestions/stacklibrary/Topics/Algebra/test_2_rectangle.xml`, STACK commit f0a8aa51 2026-10-14.
- **Title:** test_2_rectangle
- **Licence:** CC BY-SA 4.0, by STACK's authors.
- **Changed:** written out import-safe; plan written by code, with the plan reader's words.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-26)

- **Changed:** part 3's model answer, the shorter side, is now `-rn`, the width the PRT already compares with, not `rp`, the length; the plan's right answer for part 3 no longer reads as a draw (`9+rand(6)`).
- **Why:** students were shown the longer side as the shorter one, and it got 0 marks itself.
- **Checked:** tools/check_open_bank.py before: grading problem (model answer 0 on part 3); after: clean (with the follow-through check fixed in STACKER the same day: it typed a feedback variable unbound).

## Entry 3 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 4 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
