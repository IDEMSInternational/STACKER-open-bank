GOAL: Fully factorise a quartic given one root, leaving an irreducible quadratic factor.
DESCRIPTION: The student sees an expanded monic quartic and is told one root; they type its full factorisation, two linear factors and a quadratic with no real roots, into one algebraic box (`ans1`).
STRUCTURE: One part, one input, one PRT (`prt1`) with a single node.
RANDOMIZATION: `r1` is an integer -4 to 4 but not 0, 1 or -1; `r2` is 1 or -1; the quadratic is x^2+bx+c with `b` nonzero from -3 to 3 and `c` drawn above b^2/4 up to 4, so its discriminant is always negative.
ANSWER TESTS: `prt1` uses FacForm in x against `ta1`: equivalent and factored, in any arrangement.
FEEDBACK: FacForm's own messages for an unfactored or wrong answer; penalty 0.1. The worked solution takes out the given factor, spots the root ±1 of the cubic, and uses the discriminant to show the quadratic does not factorise.
KEYWORDS: factorising a quartic, factor theorem, irreducible quadratic, discriminant, linear factors, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
