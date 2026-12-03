GOAL: Solve a second-order linear ODE with two distinct real auxiliary roots subject to initial values y(0) and y'(0).
DESCRIPTION: The student solves n1 y'' - bc y' + cc y = 0 with y(0) = n4 and y'(0) = n6, and enters the particular solution y(x) in one algebraic box `ans1`. One part.
STRUCTURE: One part, one PRT `Result` with four nodes.
RANDOMIZATION: `n1` from 2 to 9, `n2` and `n3` from 1 to 9 (if equal, `n3` is raised by 5 so the roots differ), `n4` and `n6` from 1 to 3; `bc` = n1(n2+n3), `cc` = n1 n2 n3, so the roots are n2 and n3. The constants come from solving the two initial conditions and may be fractions.
ANSWER TESTS: Algebraically equivalent to `correctanswer` scores 1.
FEEDBACK: Otherwise partial credit with a message for each check: 0.34 for satisfying the ODE, 0.33 for y(0), 0.33 for y'(0); a message also says which are not met. Penalty 0. Worked solution: auxiliary equation, general form, the 2 by 2 system for A and B, final answer.
KEYWORDS: second-order differential equations, distinct real roots, auxiliary equation, characteristic equation, initial value problem, particular solution, constant coefficients, university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
