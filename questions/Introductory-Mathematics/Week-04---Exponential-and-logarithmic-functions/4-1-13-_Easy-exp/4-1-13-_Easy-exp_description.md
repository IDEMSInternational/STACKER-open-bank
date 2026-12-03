GOAL: Solve an equation between two powers of e by equating the exponents and solving the resulting linear equation.
DESCRIPTION: The student sees an equation of the form e^(ax+b) = e^c with integer a, b, c and types one value of x in a single algebraic box. One part.
STRUCTURE: One part, one input `ans1`, one PRT `prt1`.
RANDOMIZATION: `a` is an integer from 2 to 10, `b` a negative integer from -9 to -1, `c` an integer from 0 to 8; the exponent on the left is a*x + b.
ANSWER TESTS: `prt1` compares `ans1` with `ta1` = (c - b)/a by algebraic equivalence; any equivalent exact form scores 1. Floats are forbidden, so a non-integer answer must be a fraction.
FEEDBACK: No mistakes are recognised and there is no PRT feedback text. The worked solution equates the two exponents and states the value of x.
KEYWORDS: exponential equation, base e, equating exponents, linear equation, solve for x, natural exponential, introductory algebra, pre-calculus, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
