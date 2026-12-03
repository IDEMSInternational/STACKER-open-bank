GOAL: Solve a separable ODE y' = (n1 - y^2)(n2 + x^2), whose general solution is a scaled tanh, keeping a constant c.
DESCRIPTION: The equation is shown expanded, so the student must first factor it, separate the variables and integrate 1/(n1 - y^2) with a tanh substitution. One algebraic box `ans1` takes y(x); the key is sqrt(n1) tanh(sqrt(n1)(n2 x + x^3/3 + c)).
STRUCTURE: One part, one input, one PRT `Result`.
RANDOMIZATION: `n1` is an integer from 2 to 9 and `n2` an integer from 2 to 7, with no condition.
ANSWER TESTS: Node 0 gives 1 for algebraic equivalence with `correctanswer`; node 1 also gives 1 for `correctanswer2`, where the constant sits outside the bracket. Node 2 compares the derivative of the answer (`studentderiv`) with the right-hand side evaluated at the answer (`RHA`); if they agree, node 3 gives 1 when c appears in the answer (`stuvars`), else 0.
FEEDBACK: An answer that does not satisfy the equation is told so (0). A solution without c, or with another letter, is told the constant is missing or misnamed (0). A valid solution with c in an unusual form gets 1 with a note that it is in a strange form. The worked solution factors, separates, integrates with y/sqrt(n1) = tanh(u) and solves for y.
KEYWORDS: separable differential equation, first order ODE, hyperbolic tangent, tanh substitution, integral of 1/(a - y^2), general solution, arbitrary constant, university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
