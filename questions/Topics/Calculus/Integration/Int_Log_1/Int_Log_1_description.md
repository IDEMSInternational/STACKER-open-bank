GOAL: Integrate (1/x) ln(n1/x) by the substitution u = ln(n1/x).
DESCRIPTION: The student evaluates an indefinite integral of (1/x) ln(n1/x) and types the antiderivative with a constant in one algebraic box `ans1`. The answer is -(1/2) ln(n1/x)^2 + c or an equivalent, such as a form using ln(n1) - ln(x).
STRUCTURE: One part, one input, one PRT `Result`.
RANDOMIZATION: `n1` is an integer from 2 to 10.
ANSWER TESTS: Node 0 uses STACK's Int test against `correctanswer` with respect to x, which accepts any antiderivative but requires a constant of integration: 1. Node 1 checks whether the answer is the derivative of the integrand: 0 either way.
FEEDBACK: Node 1 records the "differentiated instead" mistake in the answer note but shows no message; the student appears to see only the Int test's own automatic feedback, such as a missing constant. The worked solution makes the substitution and integrates u.
KEYWORDS: indefinite integral, integration by substitution, logarithm, ln squared, reverse chain rule, constant of integration, calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
