GOAL: Differentiate a whole power of sec x by writing it as a power of 1/cos x.
DESCRIPTION: One part. The student differentiates sec(x)^n with respect to x, with a hint in the text to rewrite sec x as 1/cos x, and types the derivative in one box `ans1`.
STRUCTURE: A single part with one input `ans1` and one tree `Result`.
RANDOMIZATION: The power n (`rdm`) is drawn from 2 to 4.
ANSWER TESTS: Node 0 uses the Diff test against the derivative of `p`; any equivalent form, in sec, tan, sin or cos, scores 1.
FEEDBACK: Two nodes score 0 with a hint: the negative of the derivative (sign lost when differentiating cos x); the derivative divided by the derivative of sec x (chain rule not applied). The worked solution applies the chain rule to the power and the quotient rule to 1/cos x, with facts links to both rules.
KEYWORDS: derivative of sec, secant power, reciprocal trigonometric functions, chain rule, quotient rule, differentiation, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
