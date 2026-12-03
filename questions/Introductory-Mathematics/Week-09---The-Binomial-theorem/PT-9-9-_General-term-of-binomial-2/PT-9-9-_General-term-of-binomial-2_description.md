GOAL: Find the coefficient of a given power of x in (a + bx)^n using the general term of the binomial expansion.
DESCRIPTION: The student sees a binomial (aa + bb x) raised to the power nn and is asked for the coefficient of x^rr, entered as a number in one algebraic box `ans1`. One part.
STRUCTURE: One part, PRT `prt1` with one node.
RANDOMIZATION: `aa` and `bb` are integers from 1 to 5, `nn` from 2 to 13, `rr` from 1 to 6; nothing keeps `rr` at most `nn`.
ANSWER TESTS: `ans1` algebraically equivalent to `ta1` = binomial(nn, rr) times aa^(nn-rr) times bb^rr.
FEEDBACK: No particular mistake is recognised; penalty 0.1. The worked solution states the (r+1)th term formula, applies it and gives the value.
KEYWORDS: binomial theorem, binomial expansion, general term, coefficient of x^r, binomial coefficients, nCr, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
