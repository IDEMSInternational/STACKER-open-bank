GOAL: Evaluate a definite integral from -1 to 1 of a rational function with a repeated linear factor, using partial fractions.
DESCRIPTION: The student sees the integral from -1 to 1 of the combined form of 2/(x+9) + 37/(x+9)^2 and is asked for its exact value by partial fractions. One part with one algebraic box, `ans1`.
STRUCTURE: A single part marked by one PRT, `Result`, with one node.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: `Result` checks `ans1` with algebraic equivalence against int(p,v,rdm5,rdm4), the exact value (2 ln(10/8) plus a rational number). Score 1 or 0, penalty 0.1.
FEEDBACK: No feedback for specific mistakes. The worked solution sets up A/(x+9) + B/(x+9)^2, gives the decomposition without details, integrates, defines F, and computes F(1) - F(-1).
KEYWORDS: partial fractions, repeated linear factor, definite integral, rational function, logarithm, fundamental theorem of calculus, integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
