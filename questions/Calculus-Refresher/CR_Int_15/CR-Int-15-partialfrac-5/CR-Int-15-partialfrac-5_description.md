GOAL: Integrate a rational function with one simple linear factor and one repeated linear factor by partial fractions.
DESCRIPTION: The student sees one rational function in x, the factored combined form of a/(x+b) + a/(x+d) + a/(x+d)^2, and is asked for its indefinite integral. One part with one algebraic box, `ans1`, for the antiderivative with the constant c.
STRUCTURE: A single part marked by one PRT, `Result`, with one node.
RANDOMIZATION: `rdm1` 1 or 3 and `rdm2` 2 or 4 (the shifts, one odd and one even so they never coincide), `rdm3` 1 to 4 (the numerator of all three fractions).
ANSWER TESTS: `Result` uses the Int test in `v` against int(p,v)+c: any correct antiderivative with a constant of integration; one without the constant scores 0. Score 1 or 0, penalty 0.1.
FEEDBACK: No feedback for specific mistakes. The worked solution sets up A/(x+b) + B/(x+d) + C/(x+d)^2, clears denominators, finds A = B = C, and integrates term by term to two logarithms and a reciprocal term.
KEYWORDS: partial fractions, repeated linear factor, distinct linear factors, integration of rational functions, logarithmic integral, indefinite integral, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
