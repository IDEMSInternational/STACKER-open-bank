GOAL: Integrate sin^2(kx) using the identity sin^2(A) = (1 - cos 2A)/2.
DESCRIPTION: The student is given the half-angle identity for sin^2 and asked for the indefinite integral of sin^2(kx). One part with one algebraic box, `ans1`, for the antiderivative with the constant c.
STRUCTURE: A single part marked by one PRT, `Result`, with one node.
RANDOMIZATION: `rdm` 2 to 6, the multiple k.
ANSWER TESTS: `Result` uses the Int test in `v` against int(p,v)+c: any correct antiderivative with a constant of integration, in any equivalent trigonometric form; one without the constant scores 0. Score 1 or 0, penalty 0.1.
FEEDBACK: No feedback for specific mistakes. The worked solution rewrites the integrand with the identity, expands it, and integrates to x/2 - sin(2kx)/(4k) + c.
KEYWORDS: integration using trigonometric identities, sine squared, half-angle identity, double-angle formula, indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
