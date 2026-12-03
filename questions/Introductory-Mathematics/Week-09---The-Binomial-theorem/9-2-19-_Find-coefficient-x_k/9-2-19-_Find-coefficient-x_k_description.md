GOAL: Find the coefficient of a given power of x in (a x^3 + c/x)^n using the general term of the binomial theorem.
DESCRIPTION: The student finds the coefficient of x^k in the expansion of an expression like (3x^3 - 2/x)^7, in one algebraic box `ans1`.
STRUCTURE: One part, one tree `prt1` with a second node for one mistake.
RANDOMIZATION: `a` from 2 to 4, `c` = -(a-1), `n` is 5 or 7, `k` is n+2 or n-2; `j_val` = (3n-k)/4 is the index of the term, always a whole number; `ta` is the coefficient from the expansion.
ANSWER TESTS: `ans1` against `ta` with EqualComAss: the number itself; `expand`, `coeff` and `!` are forbidden.
FEEDBACK: A wrong answer equal to binomial(n,k) gets "you must calculate more than just the binomial coefficient" and 0; other wrong answers get 0 silently. The worked solution gives the general term, solves for r and shows the term and its coefficient. Penalty 0.1.
KEYWORDS: binomial theorem, general term, coefficient of x^k, binomial expansion, negative powers, binomial coefficient, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
