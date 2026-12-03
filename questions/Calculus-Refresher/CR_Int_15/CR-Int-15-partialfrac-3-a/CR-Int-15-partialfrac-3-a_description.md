GOAL: Integrate a rational function whose denominator is the square of a linear factor, by partial fractions over that factor and its square.
DESCRIPTION: The student sees one rational function in x of the form (ax + b)/(x - k)^2, the combined form of a/(x - k) + a/(x - k)^2, and is asked for its indefinite integral by partial fractions. One part with one algebraic box, `ans1`, for the antiderivative with the constant c.
STRUCTURE: A single part marked by one PRT, `Result`, with one node.
RANDOMIZATION: `rdm1` -1 to -4 (the factor x+`rdm1`), `rdm2` 1 to 3 (used as both partial-fraction numerators).
ANSWER TESTS: `Result` uses the Int test in `v` against int(p,v)+c: any correct antiderivative with a constant of integration; one without the constant scores 0. Score 1 or 0, penalty 0.1.
FEEDBACK: No feedback for specific mistakes. The worked solution sets the integrand equal to A/(x-k) + B/(x-k)^2, multiplies through by (x-k)^2, finds A and B, and integrates to a logarithm plus a reciprocal term.
KEYWORDS: partial fractions, repeated linear factor, integration of rational functions, logarithmic integral, indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
