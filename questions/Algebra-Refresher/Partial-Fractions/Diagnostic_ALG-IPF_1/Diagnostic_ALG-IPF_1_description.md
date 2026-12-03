GOAL: The student writes an improper rational function with a repeated linear denominator as a polynomial plus partial fractions.
DESCRIPTION: One part. The student sees a cubic over (x + l)^2 and types it as g·x + h + A/(x + l) + B/(x + l)^2 into one algebraic box `ans1`. The word divide is forbidden.
STRUCTURE: A single part marked by one tree, `Result`.
RANDOMIZATION: `l` and `hval` and `nval` are each ± an integer from 2 to 5. `gval` and `mval` are integers from 2 to 9. The numerator is built as (x + l)^2(gval·x + hval) + mval·x + nval.
ANSWER TESTS: The key `answer` is partfrac(f, x). `Result` uses EqualComAss, so the answer must match the key up to the order of terms and factors, for a mark of 1.
FEEDBACK: No messages: a wrong answer scores 0. The worked solution includes STACK's partial-fractions fact sheet, divides to get the linear quotient and linear remainder by matching coefficients, then finds A by matching and B by setting x = −l.
KEYWORDS: partial fractions, improper fractions, polynomial division, repeated linear factor, matching coefficients, rational functions, algebra refresher, diagnostic, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
