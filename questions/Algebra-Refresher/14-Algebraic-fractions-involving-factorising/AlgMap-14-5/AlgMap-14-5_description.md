GOAL: The student reduces an algebraic fraction in one variable to lowest terms by cancelling the variable and a common numerical factor.
DESCRIPTION: One part. The fraction has numerator cf1·v and denominator (cf2·v)^2 − cf3·v, all coefficients being multiples of f. The student types the fraction in lowest terms, of the form k/(f·v − m), into one algebraic box `ans`.
STRUCTURE: A single part marked by one tree, `prt1`.
RANDOMIZATION: `v` is one of a, b, c. `f` is an integer from 2 to 4. `cf1` and `cf3` are f times an integer from 1 to 4. `cf2` is always f, because rand(1) is always 0.
ANSWER TESTS: The key `ta` is factor(n/d). `prt1` checks with SingleFrac that the answer is a single fraction equivalent to `ta`, then that the gcd of its numerator and denominator is 1, which gives the mark of 1. QTEST 2 confirms the ratsimp form `ta2` is also accepted.
FEEDBACK: An equivalent single fraction with a remaining common factor gets a message to cancel common factors. A non-equivalent or non-single-fraction answer scores 0 with no message. The worked solution factorises both parts and cancels the variable and constants.
KEYWORDS: algebraic fractions, lowest terms, cancelling common factors, factorising, numerical common factor, rational expressions, algebra refresher, secondary school, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
