GOAL: Divide a monic quadratic by a linear factor without scaffolding and write it as a linear quotient plus a constant remainder over the divisor.
DESCRIPTION: A quadratic over (x+d) is shown and one box `ans4` takes the result as an algebraic expression, quotient plus remainder over the divisor, with a syntax hint of that shape.
STRUCTURE: One part, one input, one tree `prt2`.
RANDOMIZATION: `d2` from -1, -2, -3 (divisor x-1, x-2 or x-3); `a2` fixed at 1; `b2` an integer from -5 to 5, not 0; `c2` an integer from -3 to 3, not 0, so there is always a remainder.
ANSWER TESTS: AlgEquiv with `ta4` = x + b2 + c2/(x+d2) earns 0.5; a check that the answer minus c2/(x+d2) is a polynomial adds 0.5.
FEEDBACK: An equivalent answer not split gets 0.5 and a note on the form; a wrong value gets 0 with no message. Worked solution as in the rest of the trio. Penalty 0.1.
KEYWORDS: polynomial division, algebraic division, quadratic over linear, quotient and remainder, rational expression, proper fraction, introductory university mathematics, pre-calculus algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
