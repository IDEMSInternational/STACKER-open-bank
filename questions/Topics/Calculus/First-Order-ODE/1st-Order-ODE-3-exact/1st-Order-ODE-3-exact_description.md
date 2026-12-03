GOAL: Solve an exact first-order ODE by finding its potential function h(x,y) and writing the solution explicitly as y(x).
DESCRIPTION: The student sees an ODE of the form x dy/dx + y + 2k x = 0, built from h = x y + k x^2, and types an explicit y(x) in one algebraic box `ans1`. The key is y = -(c + k x^2)/x; any equivalent form with any constant is right.
STRUCTURE: One part, one input, one PRT `Result`.
RANDOMIZATION: The coefficient k in `h` is an integer from 2 to 6.
ANSWER TESTS: Node 0 checks whether the answer contains y and, if so, gives 0. Node 1 substitutes the answer into `ode` (`sa1`, then `sa2` with the derivative evaluated) and gives 1 if the result is 0. Node 2 then checks that the answer has exactly two variables (x and a constant); if not, the score is set to 0.5.
FEEDBACK: An implicit answer containing y is told the answer should be explicit. An answer that does not satisfy the ODE is shown the substitution and the nonzero result, also expanded. A solution without a constant gets 0.5 with a message asking for one. The worked solution checks exactness through the mixed partial derivatives of `p` and `q`, finds h by integrating both, and solves h = c for y.
KEYWORDS: exact differential equation, potential function, first order ODE, implicit solution, explicit solution, mixed partial derivatives, arbitrary constant, university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
