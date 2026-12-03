GOAL: Factorise a two-term polynomial in one variable by taking out the variable itself as the common factor.
DESCRIPTION: The student sees cf1 v^2 + cf2 v, with consecutive integer coefficients so no number is shared, and types the factorised form into one algebraic box. One part.
STRUCTURE: One part, one input `ans`, one tree `prt1` with a single node.
RANDOMIZATION: `v` is one of x, y, z, t; `cf1` is 1 to 6 and `cf2` = `cf1` + 1.
ANSWER TESTS: `prt1` uses FacForm in `v` against `ta`, which is v(cf1 v + cf2); the answer must be equivalent and factorised. The word factor is forbidden in the input.
FEEDBACK: No specific mistakes are recognised; a wrong answer scores 0. The worked solution names v as the common factor and shows the result. Penalty 0.1.
KEYWORDS: factorising, common factors, polynomials, taking out a variable, distributive law, algebra refresher, pre-university algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
