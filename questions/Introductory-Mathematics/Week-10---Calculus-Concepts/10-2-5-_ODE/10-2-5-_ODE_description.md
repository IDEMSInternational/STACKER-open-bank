GOAL: Find the coefficients of a quadratic that satisfies a given Euler-type differential equation by equating coefficients.
DESCRIPTION: The student finds a, b, c so that f(x) = ax^2 + bx + c satisfies α·x^2·f'' + β·x·f' + γ·f = (a given quadratic) for all x, entering them in three algebraic boxes (`ans1`, `ans2`, `ans3`). Three parts.
STRUCTURE: Three independent parts with their own trees (`prt1` to `prt3`), all from the same coefficient comparison.
RANDOMIZATION: `a` is a nonzero integer -3 to 3; `b` 1 to 3; `c` 1 to 5, not b; `alpha` a nonzero integer -5 to 5; `beta` 2 to 5; `gamma` 2 to 4; the right side is built from them.
ANSWER TESTS: Each box is compared by AlgEquiv with `ta1` = a, `ta2` = b, `ta3` = c; 1 or 0 each. The inputs forbid the * sign, so a plain number is expected.
FEEDBACK: No specific mistakes are recognised. The worked solution substitutes f, f', f'', collects powers of x and divides each coefficient by its factor (2α + 2β + γ, β + γ, γ).
KEYWORDS: differential equations, Euler equation, equating coefficients, polynomial solution, second derivative, introductory calculus, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
