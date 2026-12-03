GOAL: Differentiate e^(-mx) with the chain rule, keeping the negative factor.
DESCRIPTION: A one-part calculus refresher exercise. The student sees d/dx of e^(-mx), m from 2 to 9, and types the result into one algebraic box `ans1`; the expected answer is -m e^(-mx).
STRUCTURE: One part, one input `ans1`, one PRT `Result` with four nodes.
RANDOMIZATION: `rdm1` = -(rand(8)+2), so -2 to -9; `v` is fixed as x.
ANSWER TESTS: Node 0 uses the Diff test against diff(`p`,`v`) with variable `v`; any equivalent form scores 1.
FEEDBACK: Score 0 with feedback for: the exponential without the factor (node 1); the factor with the wrong sign (node 2); `rdm1` times e^x, exponent lost (node 3). The worked solution writes the factor times the function. Penalty 0.1.
KEYWORDS: differentiation, exponential function, exponential decay, chain rule, negative coefficient, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
