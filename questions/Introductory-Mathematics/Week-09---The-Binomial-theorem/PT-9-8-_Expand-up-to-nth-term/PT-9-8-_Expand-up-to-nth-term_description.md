GOAL: Expand two binomials up to the x^4 term and multiply the truncated expansions to find the x^3 term of the product.
DESCRIPTION: Part (a): expand (1-x)^n1 and (1+a x^2)^n2 up to the term in x^4, each in its own algebraic box (`ans1`, `ans2`). Part (b): the first terms of the product up to x^2 are shown and the student enters the next term, in x^3, in `ans3`.
STRUCTURE: Three inputs, each with its own PRT (`prt1`, `prt2`, `prt3`) placed next to it. Part (b) builds on (a) but is marked on its own.
RANDOMIZATION: `a` is 2 or 3; `n1` is an integer from 5 to 9; `n2` from 10 to 14; `k` is fixed at 4.
ANSWER TESTS: `ans1` equivalent to `ta1`, the degree-4 Taylor polynomial of `p1`; `ans2` equivalent to `ta2`, three terms up to x^4; `ans3` equivalent to `ta3`, the x^3 coefficient of the product times x^3. The word binomial is forbidden in the (a) boxes.
FEEDBACK: In `prt1` and `prt2` a wrong answer is compared coefficient by coefficient up to x^4: if all match (extra higher terms) it asks whether there are too many terms, score 0; if one or two coefficients differ it names those powers and gives 0.25; three or more wrong scores 0 without comment. `prt3` is right or wrong only. The worked solution expands both brackets by the binomial theorem, then multiplies them, dropping terms of degree 4 or more.
KEYWORDS: binomial theorem, binomial expansion, truncated expansion, product of expansions, coefficient of x^3, polynomials, introductory university mathematics, A-level further mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
