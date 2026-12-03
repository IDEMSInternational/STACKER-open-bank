GOAL: Evaluate a definite integral of a rational function by splitting it into partial fractions with two distinct linear denominators.
DESCRIPTION: The student sees a definite integral, between two positive integer limits, of a rational function in x that is the combined form of a/(x+b) + c/(x+d), and is told to use partial fractions. One part with one algebraic box, `ans1`, for the exact value in logarithms.
STRUCTURE: A single part marked by one PRT, `Result`, with one node.
RANDOMIZATION: `rdm3` is an even number 0 to 6 and `rdm4` an odd number 1 to 7 (the shifts in the two linear factors, so they never coincide), `rdm1` and `rdm2` 2 to 4 (the numerators), lower limit `rdm6` 1 to 3, upper limit `rdm5` 4 or 5. The integrand is continuous on every interval drawn.
ANSWER TESTS: `Result` checks `ans1` with algebraic equivalence against int(p,v,rdm6,rdm5). Score 1 or 0, penalty 0.1.
FEEDBACK: No feedback for specific mistakes. The worked solution writes the integrand as A/(x+b) + B/(x+d), clears denominators to find A and B, integrates to logarithms, recalls F(a) - F(b), and evaluates.
KEYWORDS: partial fractions, definite integral, rational function, logarithm, distinct linear factors, fundamental theorem of calculus, integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
