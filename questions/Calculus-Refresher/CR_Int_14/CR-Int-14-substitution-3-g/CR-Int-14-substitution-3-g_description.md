GOAL: Evaluate a definite integral of e^(sqrt t)/sqrt t by the substitution u = sqrt t.
DESCRIPTION: The student evaluates the definite integral of exp(sqrt t)/sqrt t dt between two integer limits, with the hint to substitute u = sqrt t, and enters the exact value (with powers of e) in one algebraic box `ans1`; floats and the word int are forbidden.
STRUCTURE: One part: one input `ans1`, PRT `Result` with two nodes.
RANDOMIZATION: The upper limit `rdm1` is an integer 4..7; the lower limit `rdm2` an integer 0..3.
ANSWER TESTS: Node 0 compares `ans1` with int(p,v,rdm2,rdm1) by algebraic equivalence for full marks; node 1 checks whether the derivative of `ans1` equals the integrand `p`.
FEEDBACK: An antiderivative entered instead of a number is caught at node 1 (0 marks) with a message that it has not been evaluated. Penalty 0.1. The worked solution writes t = u^2 and dt = 2u du, integrates to 2e^(sqrt t), and subtracts its values at the limits.
KEYWORDS: definite integral, integration by substitution, square root substitution, exponential, fundamental theorem of calculus, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
