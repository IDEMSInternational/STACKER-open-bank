GOAL: The student simplifies a quadratic-over-linear algebraic fraction by spotting a factor that appears with opposite signs and cancelling it.
DESCRIPTION: One part. The numerator is the expanded (x − a)(x − b) and the denominator the expanded y(a − x). The student cancels x − a against a − x and types the result, −(x − b)/y or (b − x)/y, into one algebraic box `ans`.
STRUCTURE: A single part marked by one tree, `prt1`.
RANDOMIZATION: `a` and `b` are integers from 1 to 6, drawn independently, so they may be equal.
ANSWER TESTS: The key `ta` is factor(n/d). `prt1` checks algebraic equivalence, then single-fraction form, then that the gcd of numerator and denominator is 1, which gives the mark of 1.
FEEDBACK: The tree has no messages: every wrong answer scores 0 with only its answer note. The worked solution factorises both parts and cancels x − a.
KEYWORDS: algebraic fractions, factorising quadratics, sign change, cancelling common factors, simplifying fractions, rational expressions, algebra refresher, secondary school, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
