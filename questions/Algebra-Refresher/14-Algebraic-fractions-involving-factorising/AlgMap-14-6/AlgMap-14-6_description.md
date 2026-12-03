GOAL: The student cancels the common factor x and a numerical factor from a fraction of polynomials in x and y.
DESCRIPTION: One part. The numerator is c1·x^3 − c2·x^2·y + c3·x·y^2 and the denominator c1·x^2 + c3·x·y. The student types the reduced fraction, a quadratic in x and y over a linear expression, into one algebraic box `ans`.
STRUCTURE: A single part marked by one tree, `prt1`.
RANDOMIZATION: `f` is an integer from 2 to 4. `c1` is f times an integer from 1 to 3, `c3` is f times (an integer from 1 to 3 plus `c1`), and `c2` is f times (an integer from 1 to 3 plus `c3`), so the coefficients grow and share the factor f.
ANSWER TESTS: The key `ta` is factor(n/d). `prt1` checks algebraic equivalence with `ta`, then single-fraction form, then that the gcd of numerator and denominator is 1, which gives the mark of 1.
FEEDBACK: An equivalent answer that is not a single fraction gets a message asking for a single fraction in simplest form. An equivalent single fraction with an uncancelled factor, and a non-equivalent answer, score 0 with no message. The worked solution factorises both parts and cancels x and constants.
KEYWORDS: algebraic fractions, cancelling common factors, simplest form, factorising, two variables, rational expressions, algebra refresher, secondary school, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
