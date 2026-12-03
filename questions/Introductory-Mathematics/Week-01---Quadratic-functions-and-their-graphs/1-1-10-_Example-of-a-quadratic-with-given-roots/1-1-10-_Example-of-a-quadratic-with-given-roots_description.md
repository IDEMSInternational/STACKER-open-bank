GOAL: The student builds a quadratic with two given roots, as a product of linear factors.
DESCRIPTION: Given roots x = `r1` (negative) and x = `r2` (positive), the student types any quadratic q(x) with those roots in one algebraic box `ans1`. One part.
STRUCTURE: One part; `prt1` is a six-node tree checking polynomial, degree and each root in turn.
RANDOMIZATION: `r1` is an integer -9 to -1; `r2` an integer 1 to 9, never equal to -`r1`, so sign-flipped roots are distinguishable.
ANSWER TESTS: Not a polynomial in x: 0 and stop. Degree 2 adds 0.2; vanishing at `r1` adds 0.4; vanishing at `r2` adds 0.4. Any nonzero multiple of (x - `r1`)(x - `r2`) gets 1.
FEEDBACK: Not a polynomial; wrong degree (the degree is reported); a root with the sign flipped (root at -`r1` or -`r2`, 0 for that root); a root simply missing. Penalty 0.1. The worked solution gives the factorised form.
KEYWORDS: quadratic with given roots, factorised form, roots and factors, constructing an example, factor theorem, polynomial degree, quadratic functions, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
