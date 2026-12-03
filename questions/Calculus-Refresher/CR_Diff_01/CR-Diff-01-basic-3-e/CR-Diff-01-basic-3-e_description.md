GOAL: Differentiate e^(kx), with k a whole number over pi, keeping the chain-rule factor.
DESCRIPTION: A one-part calculus refresher exercise. The student sees d/dx of e^(nx/pi), n from 2 to 7, and types the result into one algebraic box `ans1`; the expected answer is (n/pi)e^(nx/pi).
STRUCTURE: One part, one input `ans1`, one PRT `Result` with four nodes.
RANDOMIZATION: `rdm1` = (rand(6)+2)/pi; `v` is fixed as x.
ANSWER TESTS: Node 0 uses the Diff test against diff(`p`,`v`) with variable `v`; any equivalent form scores 1.
FEEDBACK: Score 0 with feedback for: the factor missing (node 1); the negated derivative (node 2); the factor kept but the exponent reduced to x (node 3). The worked solution writes the factor times the function. Penalty 0.1.
KEYWORDS: differentiation, exponential function, chain rule, constant involving pi, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
