GOAL: Integrate t^n ln(t) by parts.
DESCRIPTION: The student sees the integral of t^n log(t) with respect to t and enters its antiderivative with the constant c. One part with one algebraic box, `ans1`.
STRUCTURE: A single part marked by one PRT, `Result`, with one node.
RANDOMIZATION: `rdm` 2 to 6, the power n.
ANSWER TESTS: `Result` uses the Int test in `v` against int(p,v)+c, that is t^(n+1) ln(t)/(n+1) - t^(n+1)/(n+1)^2 + c: any correct antiderivative with a constant; one without the constant scores 0. Score 1 or 0, penalty 0.1.
FEEDBACK: No feedback for specific mistakes. The worked solution takes the logarithm as u and the power as dv, and applies the parts formula.
KEYWORDS: integration by parts, power times logarithm, natural logarithm, indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
