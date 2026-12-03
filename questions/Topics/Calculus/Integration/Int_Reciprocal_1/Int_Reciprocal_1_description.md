GOAL: Evaluate an improper integral from 0 of x to a negative fractional power, which converges at 0.
DESCRIPTION: The student evaluates the integral from 0 to n2 of 1/x^(n1/(n1+1)) and types the value in one algebraic box `ans1`, or 99999 if it cannot be evaluated. With these draws the integral always converges, to an integer.
STRUCTURE: One part, one input, one PRT `Result`.
RANDOMIZATION: `n1` is an integer from 2 to 4, `n3` = n1 + 1, and `n2` is m^(n1+1) with m an integer from 2 to 4, so the answer is (n1 + 1) m.
ANSWER TESTS: Node 0 gives 1 for algebraic equivalence with `correctanswer`. Node 1 compares the answer with `derivlimits`: 0 either way.
FEEDBACK: A match at node 1 is told it may have differentiated instead; other wrong answers get no message. The worked solution evaluates the antiderivative at the limits.
KEYWORDS: improper integral, convergence, fractional power, power rule, definite integral, integrable singularity, calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
