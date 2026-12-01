# Metadata — Introductory-Mathematics/Week-09---The-Binomial-theorem/9-4-11-_Find-Binomial-probability-borrowing-money/9-4-11-_Find-Binomial-probability-borrowing-money.xml

## Entry 1 — open bank seed

- **Source:** STACK question library, `samplequestions/stacklibrary/Introductory-Mathematics/Week-09---The-Binomial-theorem/9-4-11-(Find-Binomial-probability-borrowing-money).xml`, STACK commit f0a8aa51 2026-10-14.
- **Title:** 9.4.11 (Find Binomial probability borrowing money)
- **Licence:** CC BY-SA 4.0, by STACK's authors.
- **Changed:** written out import-safe; plan written by code, with the plan reader's words.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-26)

- **Changed:** the input's model answer is now `ta1_shown: dispsf(ta1, 2)`, the probability to two significant figures (the PRT still compares with ta1); xx is drawn as `1+rand(min(8, nn))`, never more than nn, and the plan says so.
- **Why:** the answer test (NumSigFigs, 2) wants exactly two significant figures, so the model answer shown to students, ta1 with nine, got 0 marks itself; and on 6 of its 64 draws of (nn, xx) xx was more than nn, a probability of 0 that two significant figures can't give.
- **Checked:** tools/check_open_bank.py before: grading problem (model answer 0 marks on every variant); after: clean.
