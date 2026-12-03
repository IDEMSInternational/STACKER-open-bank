GOAL: Evaluate a definite integral of t sqrt(t + c) by the substitution u = sqrt(t + c).
DESCRIPTION: The student evaluates the definite integral of t sqrt(t + c) dt between two consecutive integers, with the hint to substitute u = sqrt(t + c), and enters the exact value (with surds) in one algebraic box `ans1`; floats and the word int are forbidden.
STRUCTURE: One part: one input `ans1`, PRT `Result` with two nodes.
RANDOMIZATION: The upper limit `rdm1` is 1 or 2 and the lower limit `rdm2` one less; c (`rdm3`) is an integer 2..5.
ANSWER TESTS: Node 0 compares `ans1` with int(p,v,rdm2,rdm1) by algebraic equivalence for full marks; node 1 checks whether the derivative of `ans1` equals the integrand `p`.
FEEDBACK: An antiderivative entered instead of a number is caught at node 1 (0 marks) with a message that it has not been evaluated. Penalty 0.1. The worked solution writes t = u^2 - c and dt = 2u du, integrates a polynomial in u, and then subtracts the antiderivative's values at the limits.
KEYWORDS: definite integral, integration by substitution, square root substitution, surds, fundamental theorem of calculus, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
