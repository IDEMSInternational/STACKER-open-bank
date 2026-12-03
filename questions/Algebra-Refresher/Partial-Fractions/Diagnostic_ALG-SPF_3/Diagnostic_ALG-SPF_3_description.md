GOAL: The student decomposes a linear-over-cubic fraction with three distinct linear factors, one of them x, into partial fractions.
DESCRIPTION: One part. The student sees (a·x + b)/(x(x + c)(x + d)) and types A/x + B/(x + c) + C/(x + d) into one algebraic box `Sanswer`.
STRUCTURE: A single part marked by one tree, `Result`.
RANDOMIZATION: `a` is an integer from 2 to 9, `b` and `c` are each ± an integer from 2 to 9, and `d` has a magnitude from 2 to 9 with the opposite sign to `c`, so the factors are always distinct.
ANSWER TESTS: The key `answer` is partfrac(f, x). `Result` uses the PartFrac test with variable x, for a mark of 1.
FEEDBACK: PartFrac gives STACK's own feedback. The worked solution includes the fact sheet and finds A, B and C by substituting x = 0, x = −c and x = −d.
KEYWORDS: partial fractions, distinct linear factors, cover-up substitution, rational functions, decomposition, algebra refresher, diagnostic, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
