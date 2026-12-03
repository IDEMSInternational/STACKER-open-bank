GOAL: The student decomposes a constant over x(x + a)(b·x + c) into three partial fractions by matching coefficients.
DESCRIPTION: One part. The student sees numerat/(x(x + a)(b·x + c)) and types A/x + B/(x + a) + C/(b·x + c) into one algebraic box `ans1`.
STRUCTURE: A single part marked by one tree, `Result`.
RANDOMIZATION: `numerat` is an integer from 2 to 9. `a` and `c` are each ± an integer from 2 to 5, and `b` is an integer from 2 to 5.
ANSWER TESTS: The key `answer` is partfrac(f, x). `Result` uses the PartFrac test with variable x, for a mark of 1.
FEEDBACK: PartFrac gives STACK's own feedback. The worked solution includes the fact sheet, multiplies through, matches coefficients, finds A, then eliminates C to find B and C.
KEYWORDS: partial fractions, distinct linear factors, matching coefficients, simultaneous equations, rational functions, algebra refresher, diagnostic, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
