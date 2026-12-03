GOAL: Find the coefficient of x^4 in (ax+b)^6, using the given expansion of (ax+b)^3.
DESCRIPTION: The student is given the expanded cube of a linear binomial and enters, in `ans`, the coefficient of x^4 in its sixth power.
STRUCTURE: One part, one input, one tree `prt1`.
RANDOMIZATION: a is 2 or 3; b is an integer from -3 to 3, not 0, a or -a.
ANSWER TESTS: Node 0: algebraic equivalence with `ta`, the coefficient; full marks. Node 1: compares the answer with `w1`, meant to catch a common wrong coefficient.
FEEDBACK: Node 1 would say the student took the coefficient of x^3 instead of x (0 marks). Penalty 0.1. The worked solution squares the cube and lists the three pairs of terms (x^3 with x, x^2 with x^2, x with x^3) that give x^4, then adds them.
KEYWORDS: binomial theorem, binomial expansion, coefficient of a term, multiplying polynomials, powers of a binomial, introductory university mathematics, first year

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
