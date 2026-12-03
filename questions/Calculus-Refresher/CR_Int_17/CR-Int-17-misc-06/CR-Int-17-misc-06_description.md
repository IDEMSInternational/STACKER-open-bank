GOAL: Rewrite a^x as e^(x ln a) using logarithm laws and integrate it.
DESCRIPTION: The student is told to show, by taking natural logarithms, that a^x equals e^(x ln a), and then to find the integral of a^x with respect to x. One algebraic box (`ans1`) takes the antiderivative with a constant; the base a stays a letter.
STRUCTURE: One part, one input, one PRT (`Result`) with a single node; the rewriting step is not marked separately.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: Int test with respect to x against int(`p`,`v`)+c, that is a^x/ln(a) plus a constant; any form differing by a constant is accepted, and an answer without a constant is marked wrong.
FEEDBACK: No answer-specific feedback beyond the Int test's messages. The worked solution uses e^(ln y) = y and ln(y^k) = k ln y to rewrite the integrand, then gives the antiderivative.
KEYWORDS: integral of a^x, exponential with base a, natural logarithm, laws of logarithms, e^(x ln a), indefinite integral, constant of integration, calculus refresher, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
