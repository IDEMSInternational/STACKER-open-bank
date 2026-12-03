GOAL: Integrate an improper rational function by long division followed by partial fractions with two consecutive linear factors.
DESCRIPTION: The student sees one rational function in x whose numerator has degree 3 and denominator degree 2 (the combined form of a/(x+b) + c/(x+b+1) + x + d), with a note that the numerator's degree is higher, and is asked for its indefinite integral. One part with one algebraic box, `ans1`, for the antiderivative with the constant c.
STRUCTURE: A single part marked by one PRT, `Result`, with one node.
RANDOMIZATION: `rdm1` 1 to 3 and `rdm2` = `rdm1` + 1 (the two factors), `rdm3` -1 to -8 (constant in the polynomial part x+`rdm3`), `rdm4` 2 to 11 and `rdm5` -1 or -2 (the numerators).
ANSWER TESTS: `Result` uses the Int test in `v` against int(p,v)+c: any correct antiderivative with a constant of integration; one without the constant scores 0. Score 1 or 0, penalty 0.1.
FEEDBACK: No feedback for specific mistakes. The worked solution does the division, sets the remainder equal to A/(x+b) + B/(x+b+1), clears denominators, states A and B, and integrates to two logarithms plus a quadratic.
KEYWORDS: partial fractions, improper rational function, polynomial long division, integration of rational functions, logarithmic integral, indefinite integral, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
