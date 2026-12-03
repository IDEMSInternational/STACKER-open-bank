GOAL: The student practises finding the limit of a rational function at plus or minus infinity when numerator and denominator have the same degree.
DESCRIPTION: The student sees the limit as x tends to infinity or minus infinity of a quotient of two polynomials of equal degree, and types the value in one algebraic box `ans1` (or 1111 if it does not exist). One part.
STRUCTURE: A single part, marked by the PRT `Result` with one node.
RANDOMIZATION: `degr1` is from 3 to 9; `p1` has negative coefficients and `p2` positive ones, each from 1 to 9, for powers 1 to `degr1` (no constant term). `ind1` picks infinity or minus infinity. The key is computed by Maxima's limit and is minus the ratio of the leading coefficients.
ANSWER TESTS: `ans1` is compared with `correctanswer` by algebraic equivalence.
FEEDBACK: No mistakes are recognised by message. The worked solution divides through by the highest power and keeps the constants.
KEYWORDS: limit at infinity, rational function, leading coefficients, highest power, equal degree, horizontal asymptote, first-year calculus, A-level

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
