GOAL: Differentiate the sine of a power of x with the chain rule.
DESCRIPTION: The student differentiates sin(x^n) with respect to x. One part, one algebraic box `ans1` for the derivative.
STRUCTURE: A single part marked by the tree `Result`.
RANDOMIZATION: `rdm3` is drawn from the integers 2 to 5 and is the power inside the sine.
ANSWER TESTS: The right answer is n x^(n-1) cos(x^n); the Diff test with respect to `v` accepts any equivalent form.
FEEDBACK: Leaving out the inner derivative n x^(n-1) scores 0 with a reminder that the chain rule needs the dg/dx factor. A worked solution names the outer sine and inner power and multiplies their derivatives.
KEYWORDS: chain rule, differentiation, derivative of sine, composite functions, trigonometric functions, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
