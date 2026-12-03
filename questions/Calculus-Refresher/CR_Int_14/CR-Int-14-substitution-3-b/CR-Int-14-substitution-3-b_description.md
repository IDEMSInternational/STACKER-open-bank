GOAL: Evaluate a definite integral of (t+1)^2 (t-c)^n by the substitution u = t - c.
DESCRIPTION: The student evaluates the definite integral of (t+1)^2 (t-c)^n dt between two consecutive integers, with the hint to substitute u = t - c, and enters the exact number in one algebraic box `ans1`; floats and the word int are forbidden.
STRUCTURE: One part: one input `ans1`, PRT `Result` with two nodes.
RANDOMIZATION: The upper limit `rdm1` is an integer 1..3 and the lower limit `rdm2` is one less; the shift `rdm3` is an integer 1..4 and the power `rdm4` 2 or 3.
ANSWER TESTS: Node 0 compares `ans1` with int(p,v,rdm2,rdm1) by algebraic equivalence for full marks; node 1 checks whether the derivative of `ans1` equals the integrand `p`.
FEEDBACK: An antiderivative entered instead of a number is caught at node 1 (0 marks) with a message that it has not been evaluated. Penalty 0.1. The worked solution writes t = u + c, expands the integrand in u, integrates, substitutes back and subtracts the values at the limits.
KEYWORDS: definite integral, integration by substitution, u-substitution, polynomial integrand, fundamental theorem of calculus, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
