GOAL: Differentiate e^(mx) with the chain rule, keeping the factor m.
DESCRIPTION: A one-part calculus refresher exercise. The student sees the derivative d/dx of e^(mx), m from 2 to 7, and types the result into one algebraic box `ans1`; the expected answer is m e^(mx).
STRUCTURE: One part, one input `ans1`, one PRT `Result` with four nodes.
RANDOMIZATION: `rdm1` = rand(6)+2, an integer 2 to 7; `v` is fixed as x.
ANSWER TESTS: Node 0 uses the Diff test against diff(`p`,`v`) with variable `v`; any equivalent form scores 1.
FEEDBACK: Score 0 with feedback for: e^(mx) without the factor (node 1); -m e^(mx) (node 2); m e^x, exponent lost (node 3). The worked solution states that e^z differentiates to itself and writes m e^(mx). Penalty 0.1.
KEYWORDS: differentiation, exponential function, derivative of e^x, chain rule, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
