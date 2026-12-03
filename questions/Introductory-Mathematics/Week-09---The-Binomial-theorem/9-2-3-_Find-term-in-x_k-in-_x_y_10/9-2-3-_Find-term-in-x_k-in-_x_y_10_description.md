GOAL: Find the x^k term of (x+y)^10 by writing it as (x+y)(x+y)^9 and choosing x or y from the first bracket.
DESCRIPTION: The student gives the whole term in x^k (coefficient, power of y and power of x) in the expansion of (x+y)^10, in one algebraic box `ans1`.
STRUCTURE: One part, one tree `prt1` with a second node for one mistake.
RANDOMIZATION: `k` is one of 2 to 9; `xy` is the expansion of (x+y)^9, `xterm` and `yterm` its coefficients of x^(k-1) and x^k; `ta` = C(10,k) x^k y^(10-k) built from them.
ANSWER TESTS: `ans1` against `ta` by algebraic equivalence; `expand`, `coeff` and `!` are forbidden.
FEEDBACK: An answer equal to the coefficient alone gets a message that the term, not the coefficient, was asked for, and 0. The worked solution shows the two products that give x^k and adds them. Penalty 0.1.
KEYWORDS: binomial theorem, binomial expansion, term in x^k, Pascal's rule, (x+y)^n, term versus coefficient, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
