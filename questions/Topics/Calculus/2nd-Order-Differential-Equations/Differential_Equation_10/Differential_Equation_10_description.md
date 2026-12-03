GOAL: Solve a second-order linear ODE with a repeated auxiliary root subject to initial values y(0) and y'(0).
DESCRIPTION: The student solves n1 y'' - bc y' + cc y = 0 with y(0) = n4 and y'(0) = n6, and enters the particular solution y(x) in one algebraic box `ans1`. One part.
STRUCTURE: One part, one PRT `Result` with four nodes.
RANDOMIZATION: `n1` from 2 to 9, `n2` from 1 to 11 (the repeated root), `n4` and `n6` from 1 to 3; `bc` = 2 n1 n2, `cc` = n1 n2^2. The answer is n4 e^(n2 x) + (n6 - n2 n4) x e^(n2 x).
ANSWER TESTS: Algebraically equivalent to `correctanswer` scores 1.
FEEDBACK: Otherwise partial credit with a message for each check: 0.34 if the answer satisfies the ODE, 0.33 if it meets y(0), 0.33 if it meets y'(0); a message also says which are not met. Penalty 0. Worked solution: auxiliary equation, repeated root, A e^(mx) + B x e^(mx), constants from the initial values.
KEYWORDS: second-order differential equations, repeated root, auxiliary equation, characteristic equation, initial value problem, particular solution, constant coefficients, university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
