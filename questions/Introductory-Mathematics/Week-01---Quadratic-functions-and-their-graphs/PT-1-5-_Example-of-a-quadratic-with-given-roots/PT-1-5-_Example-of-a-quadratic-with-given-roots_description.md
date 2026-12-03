GOAL: Construct a quadratic with two given integer roots.
DESCRIPTION: The student is given roots x = r1 (negative) and x = r2 (positive) and types any quadratic q(x) with those roots into one algebraic box (`ans1`).
STRUCTURE: One part, one input, one PRT (`prt1`) that checks properties rather than a fixed answer.
RANDOMIZATION: `r1` is an integer in -9..-1; `r2` is an integer in 1..9 other than -r1, so the two roots are not opposites.
ANSWER TESTS: `prt1` first checks that `ans1` is a polynomial in x (otherwise 0 with a message), then adds 0.2 if its degree is 2, 0.4 if it vanishes at r1 and 0.4 if it vanishes at r2, so any nonzero multiple of (x-r1)(x-r2) scores 1.
FEEDBACK: A non-polynomial gets a message; a wrong degree gets a message stating the degree; a missing root gets a message naming it, and if the answer vanishes at the negated root instead (a sign error in the factor), the message says so.
KEYWORDS: quadratic with given roots, factor theorem, roots of a polynomial, factorised form, constructing examples, degree of a polynomial, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
