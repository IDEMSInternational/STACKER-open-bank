GOAL: Find the second derivative of 1/x + a·x - 3x^a, with a a negative integer.
DESCRIPTION: The student finds d²/dx² of the sum of 1/x, a linear term and a negative power of x; one part, one algebraic box `ans1`. Typing diff is forbidden.
STRUCTURE: One part with one input, marked by the PRT `Result`.
RANDOMIZATION: `rdm` = a is an integer from -5 to -2; the variable is always x.
ANSWER TESTS: The Diff answer test (with respect to `v`) against 2/x³ - 3a(a-1)x^(a-2), in any equivalent form, scores 1.
FEEDBACK: Two mistakes score 0, each with a hint: the third term's second derivative taken with the wrong sign, and stopping at the first derivative. The worked solution differentiates twice. Penalty 0.1.
KEYWORDS: second derivative, higher derivatives, power rule, negative powers, sum rule, calculus refresher

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
