GOAL: Integrate tan^2(kt) by rewriting it as sec^2(kt) - 1.
DESCRIPTION: The student sees the integral of tan^2(kt) with respect to t, with a hint to use an identity and that the derivative of tan is sec^2, and enters its antiderivative with the constant c. One part with one algebraic box, `ans1`.
STRUCTURE: A single part marked by one PRT, `Result`, with one node.
RANDOMIZATION: `rdm` 2 to 6, the multiple k.
ANSWER TESTS: `Result` uses the Int test in `v` against int(q,v)+c, that is tan(kt)/k - t + c: any correct antiderivative with a constant; one without the constant scores 0. Score 1 or 0, penalty 0.1.
FEEDBACK: No feedback for specific mistakes. The worked solution quotes tan^2(A) = sec^2(A) - 1, splits the integral in two and gives the result.
KEYWORDS: integration using trigonometric identities, tangent squared, secant squared, Pythagorean identity, indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
