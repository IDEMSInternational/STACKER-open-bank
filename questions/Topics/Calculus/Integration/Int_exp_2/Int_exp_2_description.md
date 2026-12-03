GOAL: Evaluate an improper integral over (-infinity, 0] of a linear term times an exponential, by parts and a limit.
DESCRIPTION: The student evaluates the integral from minus infinity to 0 of n1 x e^(n2 x) and types the value in one algebraic box `ans1`, or 99999 if it cannot be evaluated. The integral always converges, to -n1/n2^2.
STRUCTURE: One part, one input, one PRT `Result`.
RANDOMIZATION: `n1` is an integer from 2 to 5 and `n2` an integer from 2 to 4.
ANSWER TESTS: Node 0 gives 1 for algebraic equivalence with `correctanswer`. Node 1 compares the answer with `diffanswer`, the derivative of the integrand at 0 (equal to n1): 0 either way.
FEEDBACK: A match at node 1 is told it may have differentiated instead; other wrong answers get no message. The worked solution integrates by parts and evaluates the antiderivative between the limits.
KEYWORDS: improper integral, infinite limit, integration by parts, exponential function, convergence, definite integral, calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
