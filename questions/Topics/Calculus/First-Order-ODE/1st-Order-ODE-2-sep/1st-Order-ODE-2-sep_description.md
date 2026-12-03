GOAL: Solve a separable first-order ODE with a square-root coefficient, sqrt(n1 - x^2) y' = x (y + n2), giving the general solution with a constant c.
DESCRIPTION: The student sees the equation with random integers and types y(x) in one algebraic box `ans1`, using c for the constant. The expected answer is y = c e^(-sqrt(n1 - x^2)) - n2.
STRUCTURE: One part, one input, one PRT `Result`.
RANDOMIZATION: `n1` is an integer from 2 to 9 and `n2` an integer from 2 to 7, with no condition.
ANSWER TESTS: Node 0 gives 1 for algebraic equivalence with `correctanswer`; node 1 also gives 1 for equivalence with `correctanswer2`, the form with the constant inside the exponential, e^(c - sqrt(n1 - x^2)) - n2. Node 2 computes y'/(y + n2) from the answer (`studentderivcheck`) and compares it with x/sqrt(n1 - x^2) (`check2`), giving 0.75 if they agree.
FEEDBACK: A solution in another form (another constant letter, or no constant) gets 0.75 and is told it satisfies the equation but is not in the simplest form; anything else scores 0 with no message. The worked solution separates the variables, substitutes u = n1 - x^2, integrates and exponentiates.
KEYWORDS: first order ODE, separable differential equation, separation of variables, integration by substitution, exponential solution, arbitrary constant, general solution, university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
