GOAL: Find the coefficients of a quadratic f(x) = ax^2 + bx + c that satisfies a given Euler-type differential equation, by equating coefficients.
DESCRIPTION: The student is given alpha x^2 f''(x) + beta x f'(x) + gamma f(x) equal to a quadratic in x and enters a, b and c in three algebraic boxes `ans1`, `ans2`, `ans3`, each with its own feedback. Substituting gives a triangular system: (2 alpha + 2 beta + gamma) a, (beta + gamma) b and gamma c equal the given coefficients.
STRUCTURE: Three parts with their own PRTs (`prt1`, `prt2`, `prt3`); each coefficient is found from its own equation.
RANDOMIZATION: `a` from -3 to 3 (not 0), `b` from 1 to 3, `c` from 1 to 5 (not `b`), `alpha` from -5 to 5 (not 0), `beta` from 2 to 5 (not -a), `gamma` from 2 to 4 (not -beta or -2(a+b)); the right-hand side is built from these.
ANSWER TESTS: AlgEquiv of each box with the drawn coefficient. All words are forbidden, so only numbers are accepted.
FEEDBACK: Right or wrong for each box. The worked solution differentiates, collects coefficients, sets up the three equations and divides through. Penalty 0.1.
KEYWORDS: differential equation, Euler equation, polynomial solution, equating coefficients, second derivative, quadratic, undetermined coefficients, first-year calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
