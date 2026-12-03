GOAL: Differentiate a sum of two power terms with constant coefficients, including a fractional power, using linearity.
DESCRIPTION: The student sees f(x) = rdm1 times the rdm1-th root of x plus x^rdm2 divided by rdm2, and types f'(x) into one algebraic box `ans1`. One part.
STRUCTURE: One part, PRT `Result` with two nodes.
RANDOMIZATION: `rdm1` is an integer from 3 to 12 and `rdm2` from 4 to 19.
ANSWER TESTS: Node 0 uses STACK's Diff answer test against the derivative of `p`, which is x^(1/rdm1 - 1) + x^(rdm2 - 1): the coefficients are chosen so they cancel. The word diff is forbidden; lowest terms and answer type are checked.
FEEDBACK: One mistake is recognised: differentiating the bare powers without their coefficients (derivative of `q2`), score 0 with a reminder that constants pull through. Penalty 0.1. The worked solution differentiates each term by linearity and adds.
KEYWORDS: differentiation, linearity, constant multiple rule, sum rule, power rule, fractional exponents, roots, calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
