GOAL: Differentiate a difference of multiples of x and x^2 using linearity of differentiation.
DESCRIPTION: The student sees f(x) = rdm1 x - rdm2 x^2 and types f'(x) into one algebraic box `ans1`. One part.
STRUCTURE: One part, PRT `Result` with four nodes.
RANDOMIZATION: `rdm1` is an integer from 2 to 9 and `rdm2` from 2 to 14.
ANSWER TESTS: Node 0 uses STACK's Diff answer test against the derivative of `p`, that is rdm1 - 2 rdm2 x. The word diff is forbidden; lowest terms and answer type are checked.
FEEDBACK: Three mistakes are recognised, each scoring 0 with a reminder rule: the minus sign lost (derivative of `q1`, rdm1 + 2 rdm2 x); the coefficients forgotten (derivative of `q2`, 1 - 2x); both, with the wrong sign (derivative of `q3`, 1 + 2x). Penalty 0.1. The worked solution splits the derivative by linearity and evaluates it.
KEYWORDS: differentiation, linearity of differentiation, constant multiple rule, difference rule, power rule, polynomials, calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
