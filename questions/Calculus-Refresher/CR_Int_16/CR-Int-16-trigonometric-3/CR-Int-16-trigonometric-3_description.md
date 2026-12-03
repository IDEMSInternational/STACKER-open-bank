GOAL: Integrate sin(kx)cos(kx) using the identity sin(A)cos(A) = sin(2A)/2.
DESCRIPTION: The student is given the double-angle identity and asked for the indefinite integral of sin(kx)cos(kx). One part with one algebraic box, `ans1`, for the antiderivative with the constant c.
STRUCTURE: A single part marked by one PRT, `Result`, with one node.
RANDOMIZATION: `rdm` 2 to 5, the multiple k.
ANSWER TESTS: `Result` uses the Int test in `v` against int(p,v)+c: any correct antiderivative with a constant (so sin^2(kx)/(2k) + c, which differs by a constant, is also right); one without the constant scores 0. Score 1 or 0, penalty 0.1.
FEEDBACK: No feedback for specific mistakes. The worked solution rewrites the product as sin(2kx)/2 and integrates it to -cos(2kx)/(4k) + c.
KEYWORDS: integration using trigonometric identities, double-angle formula, product of sine and cosine, indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
