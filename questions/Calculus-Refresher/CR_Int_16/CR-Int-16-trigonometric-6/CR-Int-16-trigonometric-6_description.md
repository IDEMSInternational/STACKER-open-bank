GOAL: Integrate cos^4(kt) by applying the identity cos^2(A) = (1 + cos 2A)/2 twice.
DESCRIPTION: The student sees the integral of the fourth power of cos(kt), with a hint to square an identity for cos^2, and enters its antiderivative with the constant c. One part with one algebraic box, `ans1`.
STRUCTURE: A single part marked by one PRT, `Result`, with one node.
RANDOMIZATION: `rdm1` 1 to 3, the multiple k; the power is fixed at 4 by `k`.
ANSWER TESTS: `Result` uses the Int test in `v` against expand(int(p,v))+c: any correct antiderivative with a constant of integration, in any equivalent form; one without the constant scores 0. Score 1 or 0, penalty 0.1.
FEEDBACK: No feedback for specific mistakes. The worked solution squares the cos^2 identity, applies it again to the cos^2(2kt) term, and integrates the resulting constants and cosines of 2kt and 4kt.
KEYWORDS: integration using trigonometric identities, cosine to the fourth power, power reduction, double-angle formula, indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
