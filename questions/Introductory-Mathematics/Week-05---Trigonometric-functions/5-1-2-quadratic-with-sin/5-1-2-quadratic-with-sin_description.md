GOAL: Solve a quadratic equation in sin x by factorising and find all solutions between -pi/2 and pi/2.
DESCRIPTION: A quadratic in sin(x) equal to 0 is shown; the student enters the set of all solutions with -pi/2 <= x <= pi/2 in one algebraic box, as a set. One part.
STRUCTURE: One part: input `ans1`, PRT `prt1` with a single node.
RANDOMIZATION: `a` and `b` are drawn from -2, -1, 1, 2 and `c`, `d` from -1, 1; the equation is the expansion of (a sin x + c)(b sin x + d) = 0, so sin x is plus or minus 1 or plus or minus 1/2.
ANSWER TESTS: Algebraic equivalence of sets with {asin(-c/a), asin(-d/b)} (`ta1`); order does not matter. Full mark or 0.
FEEDBACK: No specific mistakes recognised, no partial credit for one correct root. The worked solution factorises, gives the two values of sin x and their inverse sines. Penalty 0.1.
KEYWORDS: trigonometric equations, quadratic in sin x, factorising, inverse sine, arcsin, solution set, radians, introductory university mathematics, first-year trigonometry

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
