GOAL: Integrate an improper rational function by first doing polynomial long division and then splitting the proper part into partial fractions with two distinct linear denominators.
DESCRIPTION: The student sees one rational function in x, numerator of degree 3 over a denominator of degree 2 (built as a/(2x+b) + c/x + dx + e and combined), and is asked for its indefinite integral by partial fractions. One part with one algebraic box, `ans1`, for the antiderivative including the constant of integration c.
STRUCTURE: A single part marked by one PRT, `Result`, with one node.
RANDOMIZATION: `rdm1` is 1 or 2 (the factor 2x+`rdm1`), `rdm2` 2 to 4 and `rdm3` 2 to 6 (the two fraction numerators), `rdm4` 1 to 6 and `rdm5` -1 to -4 (the linear polynomial part). No condition is needed: the two linear factors are always distinct.
ANSWER TESTS: `Result` uses the Int test in `v` (that is x) against int(p,v)+c: any correct antiderivative is accepted, but the constant of integration must be written; an antiderivative without it scores 0, as the second test case checks. Score 1 or 0, penalty 0.1.
FEEDBACK: No feedback for specific mistakes. The worked solution does the long division, sets the proper part equal to A/(2x+b) + B/x, clears denominators, states A and B, and integrates term by term to two logarithms plus a quadratic, then adds c.
KEYWORDS: partial fractions, integration of rational functions, improper rational function, polynomial long division, logarithmic integral, indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
