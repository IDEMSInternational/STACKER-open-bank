GOAL: Differentiate a positive integer power of a linear expression with the chain rule.
DESCRIPTION: The student differentiates (a + bx)^n with respect to x. One part, one algebraic box `ans1` for the derivative.
STRUCTURE: A single part marked by the tree `Result`.
RANDOMIZATION: `rdm1` from 2 to 8 (constant term), `rdm2` from 2 to 6 (coefficient of x) and `rdm3` from 2 to 4 (the power), all integers.
ANSWER TESTS: The right answer is nb(a + bx)^(n-1); the Diff test with respect to `v` accepts any equivalent form, expanded or not.
FEEDBACK: Leaving out the inner derivative b scores 0 with a reminder that the chain rule needs the dg/dx factor. A worked solution names the outer and inner functions and multiplies their derivatives.
KEYWORDS: chain rule, differentiation, composite functions, power of a linear function, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
