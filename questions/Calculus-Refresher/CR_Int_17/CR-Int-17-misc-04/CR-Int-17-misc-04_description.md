GOAL: Integrate a sum of a multiple of sqrt(t), a multiple of a power of t and a constant, using linearity and the power rule.
DESCRIPTION: The student sees the integral of a sqrt(t) + b t^m + c with respect to t and enters its antiderivative with the constant of integration. One part with one algebraic box, `ans1`.
STRUCTURE: A single part marked by one PRT, `Result`, with one node.
RANDOMIZATION: `rdm1` 2 to 8 (multiple of sqrt(t)), `rdm2` 1 to 3 (the power), `rdm3` -1 to -4 (its coefficient), `rdm4` 1 to 5 (the constant term).
ANSWER TESTS: `Result` uses the Int test in `v` against int(p,v)+c: any correct antiderivative with a constant of integration; one without the constant scores 0. Score 1 or 0, penalty 0.1.
FEEDBACK: No feedback for specific mistakes. The worked solution splits the integral by linearity, takes the constants out, and integrates each term by the power rule.
KEYWORDS: indefinite integral, linearity of integration, power rule, square root, fractional power, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
