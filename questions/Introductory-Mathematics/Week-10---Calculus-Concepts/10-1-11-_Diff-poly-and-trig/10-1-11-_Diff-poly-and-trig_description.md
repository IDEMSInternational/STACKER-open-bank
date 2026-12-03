GOAL: Differentiate a sum of a quadratic term, a linear term, sine and cosine terms and a constant.
DESCRIPTION: The student sees f(x) = a x^2 + b cos x + c x + d sin x + e and types f'(x) into one algebraic box `ans1`. One part.
STRUCTURE: One part, PRT `prt1` with one node.
RANDOMIZATION: `a` is an integer from 2 to 11; `b` from 2 to 10; `c` from 5 to 15 but not `a`; `d` from -10 to -2 with its size different from `b`; `e` from -20 to 20, not 0 nor equal to the other coefficients.
ANSWER TESTS: STACK's Diff answer test with respect to x compares `ans1` with `ta1` = 2a x - b sin x + c + d cos x. The word diff is forbidden.
FEEDBACK: No particular mistake is recognised; penalty 0.1. The worked solution recalls the power rule and the derivatives of sine and cosine and writes f' term by term.
KEYWORDS: differentiation, derivative, power rule, derivative of sine, derivative of cosine, sum rule, trigonometric functions, calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
