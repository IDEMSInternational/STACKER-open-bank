GOAL: Factorise a quadratic into two linear factors by matching coefficients.
DESCRIPTION: The student sees an expanded quadratic in v, built from two random linear brackets, and types its factorised form into one algebraic box. One part.
STRUCTURE: One part, one input `ans`, one tree `prt1` with a single node.
RANDOMIZATION: `v` is one of x, y, z, t; `cf1` is 1 to 4; `cf2` is plus or minus 1 to 4; `a` and `b` are plus or minus 1 to 9.
ANSWER TESTS: `prt1` uses FacForm in `v` against `ta` = factor((cf1 v + a)(cf2 v + b)); an equivalent, fully factorised answer scores 1, the expanded form scores 0. Common numerical factors must be taken out.
FEEDBACK: No specific mistakes are recognised; a wrong answer scores 0. The worked solution expands a general product (cx + a)(dx + b), matches coefficients, gives the values of the four constants and states the factorised form. Penalty 0.1.
KEYWORDS: factorising quadratics, quadratic trinomials, linear factors, matching coefficients, expanding brackets, algebra refresher, pre-university algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
