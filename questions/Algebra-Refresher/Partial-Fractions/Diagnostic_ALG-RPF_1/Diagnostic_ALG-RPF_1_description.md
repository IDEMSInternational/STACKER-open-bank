GOAL: The student decomposes a rational function with denominator x(x + c)^2 into partial fractions.
DESCRIPTION: One part. The student sees (a·x^2 + b)/(x(x + c)^2) and types A/x + B/(x + c) + C/(x + c)^2 with the constants found into one algebraic box `ans1`.
STRUCTURE: A single part marked by one tree, `Result`.
RANDOMIZATION: `a`, `b` and `c` are each ± an integer from 2 to 5. None of the three constants can come out zero.
ANSWER TESTS: The key `answer` is partfrac(f, x). `Result` uses the PartFrac test with variable x, which needs an equivalent answer in partial-fraction form, for a mark of 1.
FEEDBACK: PartFrac gives STACK's own feedback. The worked solution includes STACK's fact sheet, multiplies through, expands, matches coefficients and solves for A, then B, then C.
KEYWORDS: partial fractions, repeated linear factor, matching coefficients, rational functions, decomposition, algebra refresher, diagnostic, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
