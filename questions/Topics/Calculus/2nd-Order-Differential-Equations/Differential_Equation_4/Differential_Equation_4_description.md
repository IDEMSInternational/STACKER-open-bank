GOAL: Find the general solution, with constants A and B, of a second-order linear ODE whose auxiliary equation has two distinct real roots.
DESCRIPTION: The student solves n1 y'' - bc y' - cc y = 0 and enters y(x) using A and B as the arbitrary constants, with a warning to type multiplication signs. One algebraic box `ans1` (the word solve is forbidden). One part.
STRUCTURE: One part, one PRT `Result` with three nodes.
RANDOMIZATION: `n1` from 2 to 9, `n2` from 6 to 11, `n3` from 1 to 5; `bc` = n1(n2-n3), `cc` = n1 n2 n3, so the roots are n2 and -n3.
ANSWER TESTS: Algebraically equivalent to A e^(n2 x) + B e^(-n3 x), or the same with A and B swapped; either scores 1.
FEEDBACK: An answer that satisfies the ODE but is not one of those two (other constant names, one term only) gets 0 with a message that it is not the most general solution or does not use A and B; other wrong answers get 0 with no message. Penalty 0. Worked solution via the auxiliary quadratic.
KEYWORDS: second-order differential equations, linear ODE with constant coefficients, auxiliary equation, characteristic equation, distinct real roots, general solution, exponential solutions, university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
