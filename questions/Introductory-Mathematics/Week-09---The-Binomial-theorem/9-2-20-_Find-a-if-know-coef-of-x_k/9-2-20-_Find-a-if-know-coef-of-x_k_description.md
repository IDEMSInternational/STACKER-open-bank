GOAL: Find a positive constant a so that a chosen term of (x^2 + 1/(ax))^n has a given coefficient.
DESCRIPTION: The student is told the coefficient of x^k in the expansion of (x^2 + 1/(ax))^n and finds a > 0, in one algebraic box `ans1` after "a =".
STRUCTURE: One part, one tree `prt1` with a second node.
RANDOMIZATION: `a_val` is 2, 3, 4 or 5, `n` from 8 to 12, `j_val` 2 or 3; `k` = 2n - 3 `j_val`; `coef` = C(n, `j_val`)/`a_val`^`j_val`; `ta` = `a_val`.
ANSWER TESTS: `ans1` against `ta` with EqualComAss: the integer value of a; `expand`, `coeff` and `!` are forbidden.
FEEDBACK: A wrong answer equal to binomial(n,k) gets "you must calculate more than just the binomial coefficient" and 0; other wrong answers get 0. The worked solution finds the general term, solves for r, writes the coefficient in terms of a and solves for a. Penalty 0.1.
KEYWORDS: binomial theorem, general term, unknown constant, coefficient of x^k, solving for a parameter, binomial expansion, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
