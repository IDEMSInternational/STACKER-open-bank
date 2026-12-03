GOAL: The student practises finding the point of inflexion of a cubic by setting its second derivative to zero.
DESCRIPTION: The student sees a cubic x^3 - 3n x^2 + 6x + 3 and types the x-value of its point of inflexion in one algebraic box `ans1`. One part.
STRUCTURE: A single part, marked by the PRT `Result`: the key, then two named wrong values.
RANDOMIZATION: `n1` is an integer from 2 to 9 and sets the x squared coefficient, so the inflexion is at x = `n1`.
ANSWER TESTS: `ans1` must equal `n1`; the first node uses the Diff test, which for a number acts as algebraic equivalence.
FEEDBACK: The values 0 and 100 are recognised (score 0) with no message; they appear to be placeholder wrong answers. The worked solution shows the second derivative 6x - 6n1 and reads off x = `n1`.
KEYWORDS: point of inflexion, inflection point, second derivative, cubic function, curvature, differentiation, calculus, A-level, first-year calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
