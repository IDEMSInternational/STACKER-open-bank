GOAL: Find the general solution of a second-order linear homogeneous ODE with constant coefficients and two distinct real auxiliary roots.
DESCRIPTION: The student is shown y'' + c1 y' + c2 y = 0 and enters the general solution y(t) in one algebraic box `ans1`, with any two arbitrary constants. One part.
STRUCTURE: One part, one PRT `Result` with three nodes.
RANDOMIZATION: `l1` and `l2` are the roots, with `c1` = -(l1+l2) and `c2` = l1 l2. As written, `l1` runs from 1 to 6 and `l2` is 1 to 4 above it.
ANSWER TESTS: Marked by properties: the answer must satisfy the ODE, contain exactly two constants (any names), and have linearly independent parts; then it scores 1.
FEEDBACK: Not a solution: 0, showing the non-zero residual. A solution with the wrong number of constants: 0.75 with a message. Two constants but dependent terms: 0 with a message. Penalty 0.1. No worked solution.
KEYWORDS: second-order differential equations, linear ODE with constant coefficients, characteristic equation, auxiliary equation, distinct real roots, general solution, linear independence, university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
