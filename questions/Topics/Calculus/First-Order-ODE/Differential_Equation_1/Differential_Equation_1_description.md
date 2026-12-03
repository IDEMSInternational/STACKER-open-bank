GOAL: Solve a separable first-order ODE x y' + a x + b = 0 by dividing by x and integrating, keeping an arbitrary constant c.
DESCRIPTION: The student is given x dy/dx + n2 x + n1 = 0 with random integers and types the general solution y(x) in one algebraic box `ans1`, using c for the constant. The expected answer is y = -n2 x - n1 ln(abs(x)) + c.
STRUCTURE: One part, one input, one PRT `Result`.
RANDOMIZATION: `n1` is an integer from 2 to 9 and `n2` an integer from 2 to 7, with no condition.
ANSWER TESTS: Node 0 gives 1 for algebraic equivalence with `correctanswer`. Node 1 checks whether the derivative of the answer equals `fans`; both branches score 0.
FEEDBACK: An answer whose derivative is right but which is not equivalent to the key (no constant, another constant letter, ln(x) without the absolute value) scores 0 with a message that it may satisfy the ODE but has a wrong integral of 1/f(x), no constant or a constant other than c. Other wrong answers get no message. The worked solution rearranges and integrates term by term.
KEYWORDS: first order ODE, separable differential equation, general solution, arbitrary constant, integral of 1/x, natural logarithm, differential equations, university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
