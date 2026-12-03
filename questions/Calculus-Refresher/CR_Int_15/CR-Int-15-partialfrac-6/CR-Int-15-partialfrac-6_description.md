GOAL: Integrate a rational function with three distinct linear factors in the denominator by partial fractions.
DESCRIPTION: The student sees one rational function in x, the factored combined form of a/(x+b) + c/(x+d) + e/(x+f), and is asked for its indefinite integral. One part with one algebraic box, `ans1`, for the antiderivative with the constant c.
STRUCTURE: A single part marked by one PRT, `Result`, with one node.
RANDOMIZATION: `rdm1` 2 to 5, `rdm2` -1 to -3 and `rdm3` one or two below `rdm2` (the three shifts, always distinct); `rdm4` 1 or 2, `rdm5` and `rdm6` 1 to 3 (the numerators).
ANSWER TESTS: `Result` uses the Int test in `v` against int(p,v)+c: any correct antiderivative with a constant of integration; one without the constant scores 0. Score 1 or 0, penalty 0.1.
FEEDBACK: No feedback for specific mistakes. The worked solution sets up A, B and C over the three factors, clears denominators, states A, B and C, and integrates to three logarithms.
KEYWORDS: partial fractions, distinct linear factors, three linear factors, integration of rational functions, logarithmic integral, indefinite integral, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
