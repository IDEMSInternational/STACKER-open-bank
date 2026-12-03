GOAL: Find the values of k for which a damped second-order ODE has oscillating solutions, from the sign of the auxiliary equation's discriminant.
DESCRIPTION: The student sees y'' + n1 y' + k^2 y = 0 and a plot of an oscillating solution, and must give the k > 0 for which solutions look qualitatively like it, as inequalities in k (with examples of typing intervals using and/or). One algebraic box `ans1`. One part.
STRUCTURE: One part, one PRT `prt1` with six nodes.
RANDOMIZATION: `n1` = 1/(2 s^2) with s from 2 to 5 (1/8, 1/18, 1/32 or 1/50). The plotted solution uses a fixed k^2 = sqrt(n1/2) + 2, which oscillates.
ANSWER TESTS: The answer must be algebraically equivalent to k > n1/2, from the discriminant n1^2 - 4k^2 < 0; this scores 1.
FEEDBACK: Partial credit of 0.5 for k >= sqrt(n1/2), for k^2 > n1/2 (message that it is basically correct but unsimplified) and for k > sqrt(n1/2) or k < -sqrt(n1/2) (message to discard negative k); 0 for k < sqrt(n1/2). Penalty 0.1. Worked solution: substitute e^(mt), roots -n1/2 plus or minus sqrt(n1^2/4 - k^2), complex when k > n1/2.
KEYWORDS: second-order differential equations, damped oscillation, discriminant, complex roots, auxiliary equation, characteristic equation, qualitative behaviour, inequalities, parameter range, university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
