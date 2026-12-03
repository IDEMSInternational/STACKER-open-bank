GOAL: Differentiate an inverse square root of a polynomial with the chain rule.
DESCRIPTION: The student differentiates (a x^m - x^a)^(-1/2) with respect to x. One part, one algebraic box `ans1` for the derivative.
STRUCTURE: A single part marked by the tree `Result`.
RANDOMIZATION: `rdm1` from 2 to 8 (a coefficient and a power) and `rdm2` from 2 to 6 (the other power), both integers; the outer power `rdm3` is fixed at -1/2.
ANSWER TESTS: The right answer is -(1/2)(inner)^(-3/2) times the derivative of the inner polynomial; the Diff test with respect to `v` accepts any equivalent form.
FEEDBACK: Leaving out the inner derivative scores 0 with a reminder that the chain rule needs the dg/dx factor. A worked solution names the outer and inner functions and multiplies their derivatives.
KEYWORDS: chain rule, differentiation, negative fractional powers, inverse square root, composite functions, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
