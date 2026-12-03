GOAL: Differentiate a half-integer power of a quadratic with the chain rule.
DESCRIPTION: The student differentiates (a - bx + 2x^2)^r with respect to x, where r is 3/2, 5/2 or 7/2. One part, one algebraic box `ans1` for the derivative.
STRUCTURE: A single part marked by the tree `Result`.
RANDOMIZATION: `rdm1` from 2 to 8 and `rdm2` from 2 to 6 set the quadratic; `rdm3` is one of 3/2, 5/2, 7/2.
ANSWER TESTS: The right answer is r(4x - b)(a - bx + 2x^2)^(r-1); the Diff test with respect to `v` accepts any equivalent form.
FEEDBACK: Leaving out the inner derivative 4x - b scores 0 with a reminder that the chain rule needs the dg/dx factor. A worked solution names the outer and inner functions and multiplies their derivatives.
KEYWORDS: chain rule, differentiation, fractional powers, quadratic functions, composite functions, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
