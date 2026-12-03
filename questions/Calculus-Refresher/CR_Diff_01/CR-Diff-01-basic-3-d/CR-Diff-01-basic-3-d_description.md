GOAL: Differentiate c e^(-x/n) using the constant multiple and chain rules.
DESCRIPTION: A one-part calculus refresher exercise. The student sees d/dx of c e^(-x/n), c from 2 to 6 and n from 2 to 5, and types the result into one algebraic box `ans1`; the expected answer is -(c/n)e^(-x/n).
STRUCTURE: One part, one input `ans1`, one PRT `Result` with four nodes.
RANDOMIZATION: `rdm1` = -1/(rand(4)+2), so -1/2 to -1/5; `rdm2` = 2+rand(5), an integer 2 to 6; `v` is fixed as x.
ANSWER TESTS: Node 0 uses the Diff test against diff(`p`,`v`) with variable `v`; any equivalent form scores 1.
FEEDBACK: Score 0 with feedback for: the answer divided by the inner factor, i.e. the function itself (node 1); the negated derivative (node 2); the factors kept but the exponent reduced to x (node 3). The worked solution writes the inner factor times the function, then the simplified result. Penalty 0.1.
KEYWORDS: differentiation, exponential function, chain rule, constant multiple rule, exponential decay, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
