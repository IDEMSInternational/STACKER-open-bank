GOAL: Finish a polynomial division of a quadratic by a linear factor, writing the result as a linear quotient plus a constant remainder over the divisor.
DESCRIPTION: The student sees a quadratic over (x+d), with the numerator already rewritten in a small table as (x+d)(ax+b)+c over (x+d). One box `ans0` takes an algebraic expression: the split form, quotient plus remainder over the divisor. A syntax hint shows the shape ??? + ?/(x+?).
STRUCTURE: One part, one input, one tree `prt0`.
RANDOMIZATION: `d1` from 3, 4, 5; `a0` from 2, 3; `b0` an integer from -5 to 5, not 0; `c0` from -3, -1, 1, 3 (odd on purpose, so this variant differs from the all-steps version). `numer0` is the expansion of (x+d1)(a0 x+b0)+c0.
ANSWER TESTS: The first node checks AlgEquiv with `ta0` = a0 x + b0 + c0/(x+d1) for 0.5; the second checks that the answer minus c0/(x+d1) is a polynomial in x, raising the score to 1. An equivalent answer left as one fraction gets 0.5.
FEEDBACK: An equivalent answer not in the split form gets 0.5 and a note that it is not in the correct form; a wrong value gets 0 with no message. The worked solution splits the numerator into (x+d1)(a0 x+b0) plus c0 and divides each piece. Penalty 0.1.
KEYWORDS: polynomial division, algebraic division, quadratic over linear, quotient and remainder, proper fraction, rational expression, splitting a fraction, introductory university mathematics, pre-calculus algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
