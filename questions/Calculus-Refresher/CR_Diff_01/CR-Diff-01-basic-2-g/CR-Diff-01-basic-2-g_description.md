GOAL: Differentiate the sine of a negative integer multiple of z with the chain rule.
DESCRIPTION: A one-part calculus refresher exercise. The student sees sin(-mz), m from 3 to 11, and types the derivative with respect to z into one algebraic box `ans1`; the expected answer is -m cos(mz), in any equivalent form such as -m cos(-mz).
STRUCTURE: One part, one input `ans1`, one PRT `Result` with four nodes.
RANDOMIZATION: `rdm` = -(rand(9)+3), so -3 to -11; `v` is fixed as z.
ANSWER TESTS: Node 0 uses the Diff test against diff(`p`,`v`) with variable `v`; any equivalent form scores 1.
FEEDBACK: Score 0 with feedback for: the cosine without the factor (node 1); the answer with the opposite sign (node 2); `rdm` times cos(z), argument lost (node 3). The worked solution writes the factor times the cosine. Penalty 0.1.
KEYWORDS: differentiation, derivative of sine, chain rule, negative coefficient, trigonometric functions, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
