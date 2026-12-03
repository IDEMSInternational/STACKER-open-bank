GOAL: Find dy/dx for a curve given by parametric equations in powers of t.
DESCRIPTION: Given x = t - t^(1-k) and y = 1 - t^k, the student gives dy/dx in terms of t in one algebraic box `ans1`.
STRUCTURE: One part, one input, one tree `Result` with five nodes.
RANDOMIZATION: k = `rdm1` is an integer from 2 to 5; `rdm2` = 1 - k is the negative exponent in x.
ANSWER TESTS: The answer, the factored quotient -k t^(k-1)/(1 + (k-1) t^(-k)), is checked with the Diff answer test (variable t); any equivalent form is accepted.
FEEDBACK: Four mistakes score 0 with a message: the negative of the answer, dx/dy, dy/dt alone and dx/dt alone. Other wrong answers score 0 silently. The worked solution divides dy/dt by dx/dt and factorises. Penalty 0.1.
KEYWORDS: parametric differentiation, parametric equations, dy/dx, power rule, negative exponents, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
