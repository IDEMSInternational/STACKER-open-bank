GOAL: The student factorises a monic quadratic with two positive integer roots and solves it by the null factor law.
DESCRIPTION: The student sees an expanded x^2 - px + q, enters its factorisation in `ans1` (followed by "= 0") and the list of solutions in `ans2`. Two parts.
STRUCTURE: Two parts with trees `prt1` and `prt2`, marked independently.
RANDOMIZATION: `aa` and `bb` are integers 1 to 10; `fact` = (x - `aa`)(x - `bb`). Equal values give a repeated root.
ANSWER TESTS: `prt1`: `ans1` algebraically equivalent to `fact`. `prt2`: set of `ans2` equal to set of [`aa`, `bb`]. 1 mark each.
FEEDBACK: Right or wrong only. The worked solution finds the two numbers -`aa` and -`bb` and states the roots.
KEYWORDS: factorising monic quadratics, sum and product, null factor law, positive roots, solving quadratic equations, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
