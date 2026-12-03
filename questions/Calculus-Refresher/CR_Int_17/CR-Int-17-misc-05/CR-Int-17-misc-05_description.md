GOAL: Find an indefinite integral of a sum of a cosine and a multiple of a sine by using linearity.
DESCRIPTION: The student is asked for the integral of cos(k t) + m sin(t) with respect to t, with k and m small random integers, and types the antiderivative with an arbitrary constant into one algebraic box (`ans1`).
STRUCTURE: One part, one input, one PRT (`Result`) with a single node.
RANDOMIZATION: `rdm1` (the frequency k) and `rdm2` (the multiplier m) are each an integer from 2 to 5; the variable `v` is fixed as t.
ANSWER TESTS: `Result` uses STACK's Int test with respect to `v` against int(`p`,`v`)+c, so sin(k t)/k - m cos(t) plus any constant earns full marks; an antiderivative without a constant is marked wrong (the second test case checks this). Floats are forbidden and lowest terms are required.
FEEDBACK: No answer-specific feedback beyond the Int test's own messages. The worked solution splits the integral by linearity, pulls out the multiplier and integrates each term, with a link to the fact sheet on linearity.
KEYWORDS: indefinite integral, antiderivative, linearity of integration, integral of cosine, integral of sine, constant of integration, calculus refresher, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
