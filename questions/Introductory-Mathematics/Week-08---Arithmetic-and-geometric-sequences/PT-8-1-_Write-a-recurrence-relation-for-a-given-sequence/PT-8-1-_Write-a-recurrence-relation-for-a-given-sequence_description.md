GOAL: Write a recurrence relation, first term and rule, for a given arithmetic sequence.
DESCRIPTION: The student sees the first five terms of an arithmetic sequence and enters the first term a_1 in `ans1` and a_{n+1} in terms of a_n (typed a_n) in `ans2`. Two boxes.
STRUCTURE: Two independent parts with their own PRTs: `prt1` for the first term, `prt2` for the recurrence.
RANDOMIZATION: `k` is 1 to 7 and the common difference `d` is 2 to 4; the first term `a1` is k + d and `an` is the nth-term formula.
ANSWER TESTS: `ans1` must equal `ta1`; `ans2` must be algebraically equivalent to `ta2` = a_n + d.
FEEDBACK: In `prt2`, if the student gives the nth-term formula `an` instead of a recurrence, they are told so (score 0). The worked solution states the first term and that d is added each time.
KEYWORDS: recurrence relation, arithmetic sequence, common difference, first term, nth term versus recurrence, sequences and series, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
