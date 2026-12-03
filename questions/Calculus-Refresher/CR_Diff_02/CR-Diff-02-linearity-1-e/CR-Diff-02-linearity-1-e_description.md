GOAL: Differentiate a e^x + e^(-b x) term by term, using the constant multiple and chain rules.
DESCRIPTION: A one-part calculus refresher exercise on linearity. The student sees a e^x + e^(-b x), a from 2 to 5 and b from 2 to 6, and types the derivative with respect to x into one algebraic box `ans1`; the expected answer is a e^x - b e^(-b x).
STRUCTURE: One part, one input `ans1`, one PRT `Result` with four nodes and feedback variables `q1`, `q2`, `q3`.
RANDOMIZATION: `rdm1` = rand(4)+2 (2 to 5), `rdm2` = 2+rand(5) (2 to 6); `v` is fixed as x.
ANSWER TESTS: Node 0 uses the Diff test against diff(`p`,`v`) with variable `v`; any equivalent form scores 1.
FEEDBACK: Score 0 with feedback for: e^x + b e^(-b x) (node 1, derivative of `q2`); a e^x + b e^(-b x), sign of the second term wrong, told that e^(-x) differentiates to -e^(-x) (node 2); e^x - b e^(-b x) (node 3, derivative of `q3`). The worked solution splits the sum and differentiates each term. Penalty 0.1.
KEYWORDS: differentiation, linearity, sum rule, constant multiple rule, exponential function, chain rule, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
