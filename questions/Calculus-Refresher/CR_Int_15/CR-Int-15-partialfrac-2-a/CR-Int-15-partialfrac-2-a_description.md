GOAL: Evaluate a definite integral of a rational function by splitting it into partial fractions with two distinct linear denominators.
DESCRIPTION: The student sees a definite integral of one rational function in x, the product form of a/(x+b) + c/x, between two positive integer limits, and is told to use partial fractions. One part with one algebraic box, `ans1`, for the exact value (a combination of logarithms).
STRUCTURE: A single part marked by one PRT, `Result`, with one node.
RANDOMIZATION: `rdm3` 1 to 4 (the factor x+`rdm3`; the other factor is x, since `rdm4` is fixed at 0), `rdm1` and `rdm2` 2 to 4 (the numerators), lower limit `rdm6` 1 to 3, upper limit `rdm5` 4 or 5. The interval always lies where x > 0, so the integrand has no singularity there.
ANSWER TESTS: `Result` checks `ans1` with algebraic equivalence against int(p,v,rdm6,rdm5), Maxima's exact value of the integral. Score 1 or 0, penalty 0.1.
FEEDBACK: No feedback for specific mistakes. The worked solution finds A and B by clearing denominators and equating coefficients, integrates each term to a logarithm, then evaluates F at the upper limit minus F at the lower one.
KEYWORDS: partial fractions, definite integral, rational function, logarithm, distinct linear factors, fundamental theorem of calculus, integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
