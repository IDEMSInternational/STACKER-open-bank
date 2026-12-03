GOAL: Find the sum of the first n terms of a geometric progression with a fractional ratio.
DESCRIPTION: The student sees the first five terms of a geometric progression added together and types the sum of the first `n` terms in one algebraic box, as a single fraction ("+" and "*" are forbidden, lowest terms required).
STRUCTURE: One part: box `ans1`, tree `Result` with six nodes, simplification off.
RANDOMIZATION: First term `aval` from 2 to 9; ratio `rval` one of 1/2, 1/3, 1/4, 1/5, 2/3, 4/5, 3/5, 2/5; `n` from 4 to 8.
ANSWER TESTS: `sum1` = a(1 − r^n)/(1 − r); algebraic equivalence gives full marks.
FEEDBACK: Five recognised mistakes, all scoring 0 with the formula restated: a/(1 + r), ar/(1 + r), ar/(1 − r), r/(1 − r) and the sum to infinity a/(1 − r) (the last matched within 0.1, with a note that only n terms were asked). The worked solution states the partial-sum formula and the value.
KEYWORDS: geometric progression, geometric series, partial sum, sum of first n terms, common ratio, sum to infinity, arithmetic and geometric sequences, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
