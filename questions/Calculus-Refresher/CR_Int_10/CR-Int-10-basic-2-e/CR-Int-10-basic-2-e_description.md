GOAL: Integrate 1/x, the exception to the power rule, giving a logarithm of the absolute value plus a constant.
DESCRIPTION: One part. The student integrates 1/x with respect to x and types an antiderivative in one box `ans1`.
STRUCTURE: A single part with one input `ans1` and one tree `Result` of a single node.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: Node 0 uses the Int test against the integral of 1/x plus c. Its test cases show log(abs(x)) + c and log(abs(x)*c) accepted, and log(x) + c without the absolute value marked wrong.
FEEDBACK: No mistake of its own is recognised beyond the Int test's built-in messages. The worked solution explains that 1/x does not fit the power rule and gives log(abs(x)) + c.
KEYWORDS: integral of 1 over x, natural logarithm, absolute value, exception to the power rule, indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
