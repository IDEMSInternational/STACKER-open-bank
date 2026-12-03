GOAL: Differentiate a constant times the inverse sine of a scaled square using the chain rule.
DESCRIPTION: The student differentiates y = n1 arcsin(n2 x^2) and enters the derivative in one algebraic box `ans1`; the answer is 2 n1 n2 x / sqrt(1 - n2^2 x^4). One part.
STRUCTURE: One part, one PRT `Result` with three nodes.
RANDOMIZATION: `n1` and `n2` from 2 to 8.
ANSWER TESTS: The Diff test against `correctanswer` with respect to x; right scores 1.
FEEDBACK: Two recognised mistakes, each 0 with a message: differentiating as if the inside were just x (n1/sqrt(1-x^2)), told to use the chain rule; giving only the inner derivative 2 n2 x, told the chain rule was applied wrongly. Penalty 0. Worked solution: inner and outer functions and the chain rule step by step.
KEYWORDS: chain rule, differentiation, derivative of inverse sine, arcsin, composite functions, calculus, upper secondary, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
