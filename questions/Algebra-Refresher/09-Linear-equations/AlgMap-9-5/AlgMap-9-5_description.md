GOAL: Solve a linear equation in one unknown whose left side is a sum of two multiples of linear brackets, by expanding, collecting and dividing.
DESCRIPTION: The student sees an equation of the form b1(cf1 v + k1) + b2(cf2 v + k2) = 0, with the letter v drawn from x, y, z, t, and types the value of the unknown into one algebraic box. One part.
STRUCTURE: One part, one input `ans`, one tree `prt1` with a single node.
RANDOMIZATION: The unknown `v` is one of x, y, z, t; `cf1` is 1 to 3; `cf2` is `cf1` plus 1 to 3; `k1` and `b1` are negative integers from -10 to -1; `k2` and `b2` are positive integers from 1 to 10. No condition is placed on the draws.
ANSWER TESTS: `prt1` compares `ans` with `ta` = (-b1 k1 - b2 k2)/(b1 cf1 + b2 cf2) by algebraic equivalence; any equivalent exact form scores 1. The input forbids decimals and asks for fractions in lowest terms.
FEEDBACK: No specific mistakes are recognised: a wrong answer scores 0 with no hint. The worked solution expands the brackets, gathers the unknown on one side and the constants on the other, then divides by the coefficient. Penalty 0.1 per retry.
KEYWORDS: linear equations, solving equations, expanding brackets, collecting like terms, rational solutions, algebra refresher, pre-university algebra, first-year university bridging

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
