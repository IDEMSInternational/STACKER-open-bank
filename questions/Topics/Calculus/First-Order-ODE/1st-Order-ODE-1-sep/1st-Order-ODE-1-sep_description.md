GOAL: Solve a separable first-order ODE of the form x y' + a x + b = 0 by dividing by x and integrating, keeping an arbitrary constant c.
DESCRIPTION: The student is given x dy/dx + n2 x + n1 = 0 with small random integers and types the general solution y(x) in one algebraic box `ans1`, using c for the constant. The expected answer is y = -n2 x - n1 ln(abs(x)) + c.
STRUCTURE: One part, one input, one PRT `Result`.
RANDOMIZATION: `n1` is an integer from 2 to 9 and `n2` an integer from 2 to 7, drawn independently with no condition.
ANSWER TESTS: Node 0 gives 1 when the answer is algebraically equivalent to `correctanswer` (Maxima's integral, with the logarithm of abs(x), plus c). Otherwise node 1 checks that the derivative of the answer equals the required dy/dx (`fans`) and gives 0.75; node 2 then adds 0.25 if c appears in the answer.
FEEDBACK: An answer that satisfies the equation but is not equivalent to the key is told it satisfies the ODE but is not in the correct form; one with no c is also told the constant is missing and stays at 0.75. An answer that fails the derivative check scores 0 with no message. The worked solution rearranges, integrates term by term and gives y.
KEYWORDS: first order ODE, separable differential equation, general solution, arbitrary constant, integral of 1/x, natural logarithm, differential equations, university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
