GOAL: Evaluate a definite integral of sin^3(x) using a Pythagorean identity and integration by parts.
DESCRIPTION: The student evaluates the integral of sin^3(x) between two limits drawn from standard angles and types the exact value into one algebraic box (`ans1`).
STRUCTURE: One part, one input, one PRT (`Result`) with a single node.
RANDOMIZATION: The upper limit `rdm1` is one of 2pi/3, 3pi/4, 5pi/6, 2pi; the lower limit `rdm2` is one of 0, pi/6, pi/4, pi/3, pi/2, so the lower limit is always smaller.
ANSWER TESTS: Algebraic equivalence with int(`p`,`v`,`rdm2`,`rdm1`), the exact value from cos^3(x)/3 - cos(x) at the limits; decimals are forbidden, so the answer must be exact (surds allowed).
FEEDBACK: No answer-specific feedback. The worked solution writes sin^2 as 1 - cos^2, integrates by parts, solves 3 times the integral, then evaluates F at the two limits, with a link to the trigonometric-identities fact sheet.
KEYWORDS: definite integral, sine cubed, powers of sine, Pythagorean identity, integration by parts, evaluating at limits, exact values, calculus refresher, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
