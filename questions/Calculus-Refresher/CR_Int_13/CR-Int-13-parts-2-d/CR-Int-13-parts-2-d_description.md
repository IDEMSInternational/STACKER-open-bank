GOAL: Evaluate a definite integral of a multiple of x times log(x) using integration by parts and then the limits.
DESCRIPTION: The student evaluates the definite integral of k*x*log(x) dx from a lower limit of 1 or 2 to an upper limit of 3, 4 or 5, and types the exact value (it contains logarithms) into one algebraic box `ans1`; floats and the word int are forbidden.
STRUCTURE: One part: one input `ans1` marked by one PRT `Result`.
RANDOMIZATION: The coefficient `rdm2` is an integer 2..6, the upper limit `rdm3` an integer 3..5 and the lower limit `rdm4` is 1 or 2; the variable is x.
ANSWER TESTS: Node 0 of `Result` compares `ans1` with int(p,v,rdm4,rdm3) by algebraic equivalence for full marks; otherwise node 1 checks whether the derivative of `ans1` equals the integrand `p`.
FEEDBACK: An antiderivative entered instead of a number is caught at node 1 (0 marks) with a message that the integral is right but has not been evaluated. Penalty 0.1. The worked solution takes u = log(x) and dv = kx dx, finds the antiderivative, then subtracts its values at the two limits.
KEYWORDS: definite integral, integration by parts, x log x, natural logarithm, antiderivative, fundamental theorem of calculus, limits of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
