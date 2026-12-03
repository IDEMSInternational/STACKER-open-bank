GOAL: Find the coefficient of x^r in (a + bx)^n from the general term of the binomial theorem.
DESCRIPTION: The student finds the coefficient of x^r in the expansion of an expression like (3 + 2x)^9, in one algebraic box `ans1`.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: `aa` and `bb` from 1 to 5, `nn` from 2 to 13, `rr` from 1 to 6, with no condition linking `rr` and `nn`; `ta1` = C(nn,rr) aa^(nn-rr) bb^rr.
ANSWER TESTS: `ans1` against `ta1` by algebraic equivalence; the number or a form using binomial(...) and powers are right.
FEEDBACK: No specific mistakes are recognised. The worked solution recalls T(r+1) = C(n,r) x^(n-r) y^r, writes the term for this case and gives the coefficient. Penalty 0.1.
KEYWORDS: binomial theorem, general term, coefficient of x^r, binomial expansion, binomial coefficient, (a+bx)^n, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
