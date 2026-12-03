GOAL: Integrate cos(nx) for an integer n, giving sin(nx)/n plus a constant.
DESCRIPTION: The student sees the integral of cos(nx) with respect to x and enters its antiderivative with the constant c. One part with one algebraic box, `ans1`.
STRUCTURE: A single part marked by one PRT, `Result`, with one node.
RANDOMIZATION: `rdm` 4 to 13, the multiple n.
ANSWER TESTS: `Result` uses the Int test in `v` against int(p,v)+c: any correct antiderivative with a constant of integration; one without the constant scores 0. Score 1 or 0, penalty 0.1.
FEEDBACK: No feedback for specific mistakes. The worked solution only states the answer.
KEYWORDS: indefinite integral, integral of cosine, trigonometric integral, linear substitution, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
