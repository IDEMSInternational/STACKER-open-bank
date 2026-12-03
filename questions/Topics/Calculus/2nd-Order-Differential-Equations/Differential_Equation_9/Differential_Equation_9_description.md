GOAL: Find the general solution of a non-homogeneous second-order ODE with a repeated auxiliary root and an exponential right-hand side.
DESCRIPTION: The student solves n1 y'' + bc y' + cc y = e^(n4 x), using A and B for the constants, and enters y(x) in one algebraic box `ans1`. One part. The answer is the complementary function A e^(-n2 x) + B x e^(-n2 x) plus the particular integral e^(n4 x)/(n1 (n4+n2)^2).
STRUCTURE: One part, one PRT `Result` with three nodes.
RANDOMIZATION: `n1` from 2 to 9, `n2` from 1 to 6, `n4` from 2 to 6; `bc` = 2 n1 n2, `cc` = n1 n2^2, so the root -n2 is repeated and never equals n4. `n3` is drawn but not used.
ANSWER TESTS: Algebraically equivalent to `correctanswer`, or with A and B swapped; either scores 1.
FEEDBACK: An answer that satisfies the ODE but is not one of those forms (a missing constant, lowercase constants, specific constants) gets 0 with a message that it is not the most general solution or does not use A and B; an answer that does not satisfy the ODE gets 0 with a message saying so. Penalty 0. Worked solution: complementary function, trial k e^(n4 x) for the particular integral, then the sum.
KEYWORDS: second-order differential equations, non-homogeneous ODE, complementary function, particular integral, repeated root, undetermined coefficients, auxiliary equation, university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
