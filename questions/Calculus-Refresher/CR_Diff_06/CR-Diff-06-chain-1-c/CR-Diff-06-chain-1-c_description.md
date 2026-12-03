GOAL: Differentiate a negative integer power of a linear expression with the chain rule.
DESCRIPTION: The student differentiates (a + bx)^(-n) with respect to x. One part, one algebraic box `ans1` for the derivative.
STRUCTURE: A single part marked by the tree `Result`.
RANDOMIZATION: `rdm1` from 2 to 8 and `rdm2` from 2 to 6 set the linear expression; `rdm3` is drawn from -2 to -4 and is the power.
ANSWER TESTS: The right answer is -nb(a + bx)^(-n-1); the Diff test with respect to `v` accepts any equivalent form, including a fraction.
FEEDBACK: Leaving out the inner derivative b scores 0 with a reminder that the chain rule needs the dg/dx factor. A worked solution names the outer and inner functions and multiplies their derivatives.
KEYWORDS: chain rule, differentiation, negative powers, composite functions, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
