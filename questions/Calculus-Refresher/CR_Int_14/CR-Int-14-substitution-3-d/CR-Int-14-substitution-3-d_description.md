GOAL: Evaluate a definite integral of t (t^2 - c)^m by the substitution u = t^2 - c.
DESCRIPTION: The student evaluates the definite integral of t times a power (3 to 5) of (t^2 - c) between two consecutive integers (0 to 1 or 1 to 2), with the hint to substitute u = t^2 - c, and enters the exact number in one algebraic box `ans1`; floats and the word int are forbidden.
STRUCTURE: One part: one input `ans1`, PRT `Result` with two nodes.
RANDOMIZATION: The upper limit `rdm1` is 1 or 2 and the lower limit `rdm2` one less; the power `rdm3` is 2..4 (the integrand carries one extra factor, so the shown power is 3..5); c (`rdm4`) is an integer 1..4.
ANSWER TESTS: Node 0 compares `ans1` with int(p,v,rdm2,rdm1) by algebraic equivalence for full marks; node 1 checks whether the derivative of `ans1` equals the integrand `p`.
FEEDBACK: An antiderivative entered instead of a number is caught at node 1 (0 marks) with a message that it has not been evaluated. Penalty 0.1. The worked solution writes du = 2t dt, integrates the power of u, and subtracts the factored antiderivative `q1` at the limits.
KEYWORDS: definite integral, integration by substitution, u-substitution, polynomial power, fundamental theorem of calculus, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
