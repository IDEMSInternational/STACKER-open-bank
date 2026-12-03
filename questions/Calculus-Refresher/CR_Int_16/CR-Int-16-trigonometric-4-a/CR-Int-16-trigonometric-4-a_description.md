GOAL: Integrate a multiple of sin(at)cos(bt) using the product-to-sum identity.
DESCRIPTION: The student sees the integral of m sin(at)cos(bt) with respect to t and enters its antiderivative with the constant c. One part with one algebraic box, `ans1`.
STRUCTURE: A single part marked by one PRT, `Result`, with one node.
RANDOMIZATION: `rdm1` 2 to 10 and `rdm2` 1 to 4 (the multiples a and b), `rdm3` 2, 4 or 6 (the constant factor). Nothing stops a = b, in which case the difference term vanishes.
ANSWER TESTS: `Result` uses the Int test in `v` (that is t) against int(p,v)+c: any correct antiderivative with a constant of integration; one without the constant scores 0. Score 1 or 0, penalty 0.1.
FEEDBACK: No feedback for specific mistakes. The worked solution quotes sin(A)cos(B) = [sin(A+B) + sin(A-B)]/2, rewrites the integrand as a sum of sines and integrates it.
KEYWORDS: integration using trigonometric identities, product-to-sum formula, product of sine and cosine, indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
