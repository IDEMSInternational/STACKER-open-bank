GOAL: Integrate e^x sin(k x) by applying integration by parts twice and solving for the integral.
DESCRIPTION: The student finds the integral of sin(k x) e^x with respect to x, k a random integer, and types the antiderivative with a constant into one algebraic box (`ans1`).
STRUCTURE: One part, one input, one PRT (`Result`) with a single node.
RANDOMIZATION: `rdm` (k) is an integer from 2 to 5.
ANSWER TESTS: The node uses algebraic equivalence (no Int test) against int(`p`,`v`)+c, that is e^x (sin(k x) - k cos(k x))/(k^2 + 1) + c. Only an answer whose constant is the letter c, in an equivalent form, is accepted.
FEEDBACK: No answer-specific feedback. The worked solution applies parts twice, collects the original integral on the left and divides by k^2 + 1, with a link to the integration-by-parts fact sheet.
KEYWORDS: integration by parts, repeated integration by parts, e^x sin(kx), exponential times sine, solving for the integral, indefinite integral, calculus refresher, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
