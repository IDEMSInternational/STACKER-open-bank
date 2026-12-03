GOAL: The student splits a fraction with two distinct linear factors in the denominator into partial fractions.
DESCRIPTION: One part. The student sees (a·x + b)/((x + c)(x + d)) and types A/(x + c) + B/(x + d) with the integer constants into one algebraic box `Sanswer`.
STRUCTURE: A single part marked by one tree, `Result`.
RANDOMIZATION: The constants are drawn first: `Aval` and `Bval` are each ± an integer from 1 to 9, `c` is ±1 and `d` is ± an integer from 2 to 9. The numerator is built from them, so the constants are always nonzero integers.
ANSWER TESTS: The key `answer` is partfrac(f, x). `Result` uses the PartFrac test with variable x, for a mark of 1.
FEEDBACK: PartFrac gives STACK's own feedback. The worked solution includes the fact sheet, multiplies through and finds A and B by substituting x = −c and x = −d.
KEYWORDS: partial fractions, distinct linear factors, cover-up substitution, rational functions, decomposition, algebra refresher, diagnostic, secondary school, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
