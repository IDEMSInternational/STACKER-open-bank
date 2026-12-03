GOAL: Expand a product of three two-term brackets in x, y and z.
DESCRIPTION: The student sees (ax − y)(by − z)(cz − x) and enters the fully expanded polynomial in one algebraic box `ans`. One part.
STRUCTURE: A single part with one input and `prt1`, a two-node tree.
RANDOMIZATION: `a`, `b`, `c` are drawn independently from 1 to 4.
ANSWER TESTS: Node 0 compares `ans` with `ta`, the expanded polynomial, by EqualComAss for full marks. Node 1 appears to test algebraic equivalence with `ta`, catching an unexpanded answer. The word expand is forbidden.
FEEDBACK: An equivalent but unexpanded answer scores 0 with a message to multiply out the brackets. The general feedback expands the last two brackets first, then multiplies by the first. Penalty 0.1.
KEYWORDS: expanding brackets, product of three factors, distributive law, removing brackets, polynomials in several variables, algebra refresher, pre-university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
