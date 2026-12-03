GOAL: Differentiate sin(kz), with k a random fraction, keeping the chain-rule factor.
DESCRIPTION: A one-part calculus refresher exercise. The student sees sin(kz) with k a positive fraction and types the derivative with respect to z into one algebraic box `ans1`; the expected answer is k cos(kz).
STRUCTURE: One part, one input `ans1`, one PRT `Result` with four nodes.
RANDOMIZATION: `rdm` = (2*rand(4)+3)/(2*rand(5)+2): an odd 3 to 9 over an even 2 to 10, reduced by Maxima; `v` is fixed as z.
ANSWER TESTS: Node 0 uses the Diff test against diff(`p`,`v`) with variable `v`; any equivalent form scores 1.
FEEDBACK: Score 0 for each of: cos(kz) without the factor (node 1); -k cos(kz) with a wrong sign (node 2); k cos(z) with the argument lost (node 3), each with a short reminder of the rule. The worked solution writes k times cos(kz). Penalty 0.1.
KEYWORDS: differentiation, derivative of sine, chain rule, trigonometric functions, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
