GOAL: The student reduces an algebraic fraction to lowest terms by taking out a common variable factor and cancelling it.
DESCRIPTION: One part. The student sees a fraction with a monomial numerator cf1·v and a denominator cf2·v + cf3·v^2, and types the fraction in lowest terms, cf1/(cf3·v + cf2), into one algebraic box `ans`.
STRUCTURE: A single part marked by one tree, `prt1`.
RANDOMIZATION: The variable `v` is one of x, y, z, t. `cf1` is an integer from 1 to 4, and `cf2` and `cf3` are the next two consecutive integers, so the three coefficients have no common factor.
ANSWER TESTS: The key `ta` is factor(n/d). `prt1` first checks algebraic equivalence with `ta`, then that the answer is a single fraction, then that the greatest common divisor of its numerator and denominator is 1. Only an answer passing all three scores 1.
FEEDBACK: A non-equivalent answer gets a message saying so. An equivalent single fraction that still has a common factor (such as the original fraction) gets a message that it is not in its simplest form. An equivalent answer that is not a single fraction scores 0 with no message. The worked solution factorises the denominator, cancels `v` and shows the result.
KEYWORDS: algebraic fractions, simplifying fractions, lowest terms, factorising, common factor, cancelling, rational expressions, algebra refresher, secondary school, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
