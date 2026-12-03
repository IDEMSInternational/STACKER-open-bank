GOAL: Find dy/dx for a curve given by parametric equations mixing exponentials and powers.
DESCRIPTION: Given x = e^(k t) + t and y = e^t + t^k, the student gives dy/dx in terms of t in one algebraic box `ans1`.
STRUCTURE: One part, one input, one tree `Result` with five nodes.
RANDOMIZATION: k = `rdm1` is an integer from 2 to 5.
ANSWER TESTS: The answer (e^t + k t^(k-1))/(k e^(k t) + 1) is checked against its factored form `tn1` with the Diff answer test (variable t); any equivalent form is accepted.
FEEDBACK: Four mistakes score 0 with a message: the negative of the answer, dx/dy (`tn2`), dy/dt alone and dx/dt alone. Other wrong answers score 0 silently. The worked solution divides dy/dt by dx/dt and factorises. Penalty 0.1.
KEYWORDS: parametric differentiation, parametric equations, dy/dx, exponential function, power rule, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
