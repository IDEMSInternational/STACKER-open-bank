GOAL: Find the second derivative of a polynomial of degree four by differentiating it twice.
DESCRIPTION: The student is given a quartic f(x) = a x^4 + b x^3 + c x^2 + d x + e with integer coefficients and types f''(x) into one algebraic box `ans1`. One part.
STRUCTURE: A single part with one input and one PRT `prt1`.
RANDOMIZATION: The leading coefficient `a` is an integer from -5 to 5, never 0, so the polynomial is always quartic; the other four coefficients are integers from -5 to 5 (zero allowed, so some terms may vanish).
ANSWER TESTS: The right answer is `ta1`, the derivative taken twice, a quadratic 12a x^2 + 6b x + 2c. The Diff answer test (with respect to x) accepts any algebraically equivalent form; floats are forbidden.
FEEDBACK: One node: full marks or zero, with no specific hints beyond the Diff test's own built-in remarks. The worked solution shows f, then f', then f''. Penalty 0.1.
KEYWORDS: second derivative, differentiation, power rule, polynomial, quartic, higher derivatives, calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
