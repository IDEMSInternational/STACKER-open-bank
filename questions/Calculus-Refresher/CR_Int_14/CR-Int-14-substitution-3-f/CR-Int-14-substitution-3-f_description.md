GOAL: Evaluate a definite integral of sin(sqrt t)/sqrt t by the substitution u = sqrt t.
DESCRIPTION: The student evaluates the definite integral of sin(sqrt t)/sqrt t dt between limits that are squares of multiples of pi, with the hint to substitute u = sqrt t, and enters the exact number in one algebraic box `ans1`; floats and the word int are forbidden.
STRUCTURE: One part: one input `ans1`, PRT `Result` with two nodes.
RANDOMIZATION: The upper limit `rdm1` is one of 9pi^2/4, 4pi^2, 9pi^2; the lower limit `rdm2` one of 0, pi^2/4, pi^2.
ANSWER TESTS: Node 0 compares `ans1` with int(p,v,rdm2,rdm1) by algebraic equivalence for full marks; node 1 checks whether the derivative of `ans1` equals the integrand `p`.
FEEDBACK: An antiderivative entered instead of a number is caught at node 1 (0 marks) with a message that it has not been evaluated. Penalty 0.1. The worked solution writes dt = 2u du, integrates to -2cos(sqrt t), and subtracts its values at the limits.
KEYWORDS: definite integral, integration by substitution, square root substitution, trigonometric integral, fundamental theorem of calculus, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
