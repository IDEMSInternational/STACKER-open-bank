GOAL: Find the derivative of x^3 from the limit definition of the derivative.
DESCRIPTION: The student is asked to differentiate f(x) = x^3 from first principles and enters the derivative in one algebraic box `ans1`. One part.
STRUCTURE: A single part with one tree, `prt1`.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: `prt1` checks `ans1` against `ta1` = 3x^2 with AlgEquiv; any equivalent form scores 1. Only the final derivative is checked, not the limit working.
FEEDBACK: No specific mistakes are recognised. The worked solution writes the difference quotient ((x+h)^3 - x^3)/h, expands it to 3x^2 + 3xh + h^2 and lets h tend to 0.
KEYWORDS: derivative from first principles, definition of the derivative, difference quotient, limit, power rule, introductory calculus, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
