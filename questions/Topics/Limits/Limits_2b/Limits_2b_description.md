GOAL: The student practises finding the limit at infinity of a rational function whose denominator has higher degree than its numerator.
DESCRIPTION: The student sees the limit at infinity or minus infinity of a quotient of polynomials, denominator one degree higher, and types the value (0) in one algebraic box `ans1`, or 1111 if it does not exist. One part.
STRUCTURE: A single part, marked by the PRT `Result` with one node.
RANDOMIZATION: `degr1` is from 3 to 9; `p1` has degree `degr1` - 1 with negative coefficients, `p2` degree `degr1` with positive ones. `ind1` picks infinity or minus infinity. The key, computed by Maxima's limit, is always 0.
ANSWER TESTS: `ans1` is compared with `correctanswer` by algebraic equivalence.
FEEDBACK: No mistakes are recognised by message. The worked solution divides through by the highest power of the denominator.
KEYWORDS: limit at infinity, rational function, degree comparison, limit zero, horizontal asymptote, first-year calculus, A-level

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
