GOAL: Differentiate a difference of two scaled powers of x using the power rule and linearity.
DESCRIPTION: The student differentiates f(x) = r1·x - r2·x^2 and enters f'(x) in one algebraic box `ans1`. One part.
STRUCTURE: A single part with one tree, `Result`, of four nodes.
RANDOMIZATION: `rdm1` is an integer 2 to 9 and `rdm2` an integer 2 to 14.
ANSWER TESTS: Node 0 uses the Diff test against r1 - 2·r2·x; any equivalent form scores 1. The input forbids `diff`, floats and fractions not in lowest terms.
FEEDBACK: Three mistakes score 0 with a hint: a lost minus sign (r1 + 2·r2·x), forgotten coefficients (1 - 2x), and both together (1 + 2x). The worked solution gives the derivative directly.
KEYWORDS: differentiating polynomials, power rule, constant multiple rule, difference rule, linearity, introductory calculus, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
