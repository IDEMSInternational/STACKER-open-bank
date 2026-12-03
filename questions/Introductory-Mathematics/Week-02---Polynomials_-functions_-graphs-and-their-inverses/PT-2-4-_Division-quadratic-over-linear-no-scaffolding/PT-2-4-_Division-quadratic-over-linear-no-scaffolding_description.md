GOAL: Divide a quadratic by a linear factor and write the result as a linear polynomial plus a remainder fraction.
DESCRIPTION: The student sees a quadratic over x + d (here x - 1, x - 2 or x - 3) and types the result in one algebraic box (`ans4`), prefilled with a template of the form polynomial plus constant over (x - ?).
STRUCTURE: One part, one PRT (`prt2`) with two nodes: value first, then form.
RANDOMIZATION: `d2` is -1, -2 or -3; `b2` a nonzero integer from -5 to 5; `c2` a nonzero integer from -3 to 3; the numerator is (x+d2)(x+b2)+c2 expanded.
ANSWER TESTS: Node 0: algebraic equivalence with `ta4` = x + b2 + c2/(x+d2), worth 0.5. Node 1: checks that the answer minus the remainder fraction is a polynomial, worth another 0.5, so retyping the original fraction earns only half.
FEEDBACK: An answer of the right value but wrong form gets 0.5 and a note that it is not in the right form. The worked solution splits the numerator into the divisor times the quotient plus the remainder. Penalty 0.1.
KEYWORDS: polynomial division, algebraic division, quotient and remainder, rational functions, improper algebraic fractions, introductory university mathematics, algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
