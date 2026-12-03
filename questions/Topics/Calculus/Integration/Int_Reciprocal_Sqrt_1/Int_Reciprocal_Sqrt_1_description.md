GOAL: Integrate 1/sqrt(a^2 - b^2 x^2) by a sine substitution, giving an inverse sine.
DESCRIPTION: The student evaluates the indefinite integral of 1/sqrt(n1^2 - n2^2 x^2) and types the antiderivative with a constant in one algebraic box `ans1`. The answer is (1/n2) asin(n2 x/n1) + c.
STRUCTURE: One part, one input, one PRT `Result`.
RANDOMIZATION: `n1` is an integer from 1 to 9 and `n2` an integer from 2 to 9, with no condition.
ANSWER TESTS: Node 0 uses the Int test against `correctanswer` with respect to x, which requires a constant: 1. Node 1 checks whether the answer is the derivative of the integrand: 0 either way.
FEEDBACK: Node 1 records the "differentiated instead" mistake in the answer note but shows no message; the student appears to see only the Int test's own feedback. The worked solution substitutes (n2/n1) x = sin(u) and integrates.
KEYWORDS: indefinite integral, trigonometric substitution, inverse sine, arcsin, reciprocal square root, constant of integration, calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
