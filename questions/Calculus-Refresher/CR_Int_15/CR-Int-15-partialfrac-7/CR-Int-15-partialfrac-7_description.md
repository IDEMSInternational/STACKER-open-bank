GOAL: Integrate a rational function with three distinct linear factors, one of the form 2x + b, by partial fractions.
DESCRIPTION: The student sees one rational function in x, the factored combined form of a/(2x+b) + c/(x+d) + e/(x+f), and is asked for its indefinite integral. One part with one algebraic box, `ans1`, for the antiderivative with the constant c.
STRUCTURE: A single part marked by one PRT, `Result`, with one node.
RANDOMIZATION: `rdm1` odd 1 to 5 (factor 2x+`rdm1`), `rdm2` 1 to 3, `rdm3` -1 to -5 (the other two shifts); numerators `rdm4` -1 or -2, `rdm5` 1 to 3, `rdm6` -1 to -3. The three roots are always distinct (one half-integer, one negative, one positive integer).
ANSWER TESTS: `Result` uses the Int test in `v` against int(p,v)+c: any correct antiderivative with a constant of integration; one without the constant scores 0. Score 1 or 0, penalty 0.1.
FEEDBACK: No feedback for specific mistakes. The worked solution sets up A, B and C, clears denominators, states them, and integrates to three logarithms, the first with a factor 1/2.
KEYWORDS: partial fractions, distinct linear factors, integration of rational functions, logarithmic integral, linear substitution, indefinite integral, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
