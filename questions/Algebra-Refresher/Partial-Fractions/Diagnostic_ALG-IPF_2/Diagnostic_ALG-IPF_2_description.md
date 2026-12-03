GOAL: The student writes a cubic over an irreducible quadratic as a linear polynomial plus a proper fraction over that quadratic.
DESCRIPTION: One part. The student sees a cubic over aval·x^2 + bval·x + cval and types it as a linear polynomial plus (linear)/(the same quadratic) into one algebraic box `ans1`. The word divide is forbidden.
STRUCTURE: A single part marked by one tree, `Result`.
RANDOMIZATION: `aval` and `cval` are integers from 2 to 9 and `bval` is ±1, so the quadratic never factorises. `gval` and `mval` are integers from 2 to 9, `hval` and `nval` are ± an integer from 2 to 5.
ANSWER TESTS: The key `answer` is partfrac(f, x). `Result` uses EqualComAss, so the answer must match the key up to the order of terms and factors, for a mark of 1.
FEEDBACK: No messages: a wrong answer scores 0. The worked solution includes STACK's partial-fractions fact sheet, sets up the division with unknown coefficients and matches coefficients.
KEYWORDS: improper fractions, polynomial division, partial fractions, irreducible quadratic, matching coefficients, rational functions, algebra refresher, diagnostic, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
