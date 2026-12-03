GOAL: Evaluate a definite integral of a rational function with two distinct linear factors by partial fractions, on an interval where both factors are negative.
DESCRIPTION: The student sees the definite integral from -1 to 0 of the combined form of 4/(x-1) + 3/(x-2) and is asked for its exact value using partial fractions. One part with one algebraic box, `ans1`.
STRUCTURE: A single part marked by one PRT, `Result`, with one node.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: `Result` checks `ans1` with algebraic equivalence against int(p,v,rdm6,rdm5), the exact value (equivalent to -ln 2 - 3 ln 3). Score 1 or 0, penalty 0.1.
FEEDBACK: No feedback for specific mistakes. The worked solution skips the decomposition details, states the partial fractions, integrates each to a logarithm, and evaluates F(0) - F(-1).
KEYWORDS: partial fractions, definite integral, rational function, logarithm, absolute value in logarithm, fundamental theorem of calculus, integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
