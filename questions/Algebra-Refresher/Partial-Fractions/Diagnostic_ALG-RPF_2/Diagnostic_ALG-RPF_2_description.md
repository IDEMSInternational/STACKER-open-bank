GOAL: The student decomposes a rational function with one simple and one repeated linear factor into partial fractions.
DESCRIPTION: One part. The student sees (a·x + b)/((x + c)(x + d)^2) and types A/(x + c) + B/(x + d) + C/(x + d)^2 with the constants found into one algebraic box `ans1`.
STRUCTURE: A single part marked by one tree, `Result`.
RANDOMIZATION: `a` is an integer from 1 to 9, `b` is ± an integer from 1 to 9, `c` is ±1 and `d` is ± an integer from 2 to 9, so the two factors are always different.
ANSWER TESTS: The key `answer` is partfrac(f, x). `Result` node 0 uses PartFrac with variable x for the mark of 1. If that fails, it checks algebraic equivalence and, for an equivalent answer, whether it is just the original fraction.
FEEDBACK: An unchanged copy of the original fraction gets a message that it is the expression started with. Another equivalent answer not in partial fractions gets a message saying so. A non-equivalent answer scores 0 with no message. The worked solution includes the fact sheet and finds A, C and B by substituting x = −c, x = −d and x = 0.
KEYWORDS: partial fractions, repeated linear factor, cover-up substitution, rational functions, decomposition, algebra refresher, diagnostic, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
