GOAL: Integrate sqrt(1 - x^2) with the trigonometric substitution x = sin(u).
DESCRIPTION: The student is told to use the substitution x = sin(u) to find the integral of sqrt(1 - x^2) with respect to x, and types the antiderivative in x with a constant into one algebraic box (`ans1`).
STRUCTURE: One part, one input, one PRT (`Result`) with a single node.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: Int test with respect to x against int(`p`,`v`)+c, that is arcsin(x)/2 + x sqrt(1 - x^2)/2 plus a constant; any form differing by a constant is accepted.
FEEDBACK: No answer-specific feedback beyond the Int test's messages. The worked solution substitutes, reduces the integrand to cos^2(u), uses the double-angle identity to integrate, and then substitutes back to x.
KEYWORDS: trigonometric substitution, integration by substitution, square root of 1 minus x squared, cos squared, double-angle identity, arcsin, indefinite integral, calculus refresher, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
