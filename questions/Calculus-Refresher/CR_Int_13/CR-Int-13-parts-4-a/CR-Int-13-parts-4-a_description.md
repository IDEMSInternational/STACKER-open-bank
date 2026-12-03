GOAL: Evaluate a definite integral of x^2 cos(x) between multiples of pi by integrating by parts twice.
DESCRIPTION: The student evaluates the definite integral of x^2 cos(x) dx from a non-positive multiple of pi to a positive multiple of pi and enters the exact value (in terms of pi) in one algebraic box `ans1`; floats and the word int are forbidden.
STRUCTURE: One part: one input `ans1`, PRT `Result` with two nodes.
RANDOMIZATION: The upper limit `rdm2` is one of pi/4, pi/2, 3pi/2, 2pi; the lower limit `rdm3` is minus one of 0, pi/4, pi/2, 3pi/2, 2pi; `rdm1` is fixed at 1.
ANSWER TESTS: Node 0 compares `ans1` with int(p,v,rdm3,rdm2) by algebraic equivalence for full marks; node 1 checks whether the derivative of `ans1` equals the integrand `p`.
FEEDBACK: An antiderivative entered instead of a number is caught at node 1 (0 marks, quiet test) with a message that it has not been evaluated. Penalty 0.1. The worked solution applies parts with u = x^2, then with u = 2x, gives the antiderivative, and evaluates it at the limits.
KEYWORDS: definite integral, integration by parts, repeated integration by parts, x squared cos x, trigonometric integral, limits involving pi, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
