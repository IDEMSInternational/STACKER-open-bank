GOAL: Expanding the product of two linear brackets into a quadratic polynomial.
DESCRIPTION: The student expands (p x + c)(q x + d) with integer coefficients and types the expanded quadratic in one algebraic box (`ans`).
STRUCTURE: One part, one PRT (`prt1`).
RANDOMIZATION: `a`, `b` from 1 to 10; `e`, `f` each -1 or 1, giving constants `c` = `a` times `e` and `d` = `b` times `f`; `cf1` and `cf2` are the x-coefficients.
ANSWER TESTS: `prt1` node 0 checks `ans` with EqualComAss against `ta`, the expanded polynomial: full marks. Node 1 recognises an equivalent answer not multiplied out and scores 0 with a message. The box forbids the word expand and requires lowest terms.
FEEDBACK: Tells a student who leaves brackets that the answer is equivalent but must be multiplied out. The worked solution shows the four products and the collected result.
KEYWORDS: expanding brackets, multiplying binomials, FOIL, distributive law, quadratic expansion, collecting like terms, polynomials, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
