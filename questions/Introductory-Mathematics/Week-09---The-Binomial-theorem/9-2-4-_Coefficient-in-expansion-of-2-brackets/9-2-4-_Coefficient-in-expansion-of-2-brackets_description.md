GOAL: Find the coefficient of x in the product of two linear brackets by collecting the cross terms.
DESCRIPTION: The student gives the coefficient of x in the expansion of (ax+b)(cx+d), with small nonzero integers, in one algebraic box `ans`.
STRUCTURE: One part, one tree `prt1` with a second node for one mistake.
RANDOMIZATION: `a`, `b`, `c`, `d` are integers from -4 to 4, never 0; `ta` = ad + bc; `w1` = ac.
ANSWER TESTS: `ans` against `ta` by algebraic equivalence; the answer must be a number in lowest terms, and `expand` is forbidden.
FEEDBACK: An answer equal to ac (the coefficient of x^2) gets a message saying so, and 0. The worked solution shows the full expansion and reads off the coefficient. Penalty 0.1.
KEYWORDS: expanding brackets, product of linear factors, coefficient of x, collecting like terms, algebra, binomial expansion preparation, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
