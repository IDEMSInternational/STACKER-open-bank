GOAL: Integrate the exponential of a linear expression, e^(n2 - n1 x), by a linear substitution.
DESCRIPTION: The student evaluates the indefinite integral of `f` = e^(n2 - n1 x) and types the antiderivative with a constant in one algebraic box `ans1`. The answer is -(1/n1) e^(n2 - n1 x) + c.
STRUCTURE: One part, one input, one PRT `Result`.
RANDOMIZATION: `n1` is an integer from 2 to 9 and `n2` an integer from 1 to 9.
ANSWER TESTS: Node 0 uses the Int test against `correctanswer` with respect to x, which requires a constant: 1. Node 1 checks whether the answer is the derivative of `f`: 0 either way.
FEEDBACK: Node 1 records the "differentiated instead" mistake but shows no message; the student appears to see only the Int test's own feedback. The worked solution substitutes u = n2 - n1 x and integrates.
KEYWORDS: indefinite integral, exponential function, linear substitution, reverse chain rule, constant of integration, calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
