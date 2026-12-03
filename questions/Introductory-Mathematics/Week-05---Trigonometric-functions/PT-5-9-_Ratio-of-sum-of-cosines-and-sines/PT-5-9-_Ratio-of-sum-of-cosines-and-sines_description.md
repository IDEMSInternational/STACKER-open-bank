GOAL: Use the sum-to-product identities to reduce a ratio of a cosine difference over a sine sum to a single tangent tan(nx).
DESCRIPTION: The student sees (cos(bx) - cos(ax))/(sin(bx) + sin(ax)) for two random integers b < a and must rewrite it as tan(nx) with integer n. One part, one algebraic box `ans1` taking the tangent expression.
STRUCTURE: A single part with one input and one PRT `prt1`.
RANDOMIZATION: `b1` is an integer from 2 to 11; `a1` is `b1` plus 4, 6, 8 or 10, so the half-difference `B1` = (a1 - b1)/2 is always an integer from 2 to 5 and the answer is tan(B1 x).
ANSWER TESTS: Right answer `ta1` = tan(B1*x). Node 0 checks algebraic equivalence with `ta1` (scores 0, only a gate); node 1 then checks EqualComAss against `ta1`, so only a single tangent written as tan(B1 x), up to order of factors, earns the mark. An equivalent but unreduced form (such as sin over cos, or the original ratio) passes the gate and scores 0.
FEEDBACK: No answer-specific feedback; a wrong or unreduced answer simply scores 0. The worked solution applies cos b - cos a = 2 sin(A1 x) sin(B1 x) and sin b + sin a = 2 sin(A1 x) cos(B1 x), cancels the common sine and concludes tan(B1 x). Penalty 0.1.
KEYWORDS: sum to product identities, trigonometric identities, difference of cosines, sum of sines, tangent, simplifying trigonometric expressions, introductory university mathematics, A-level trigonometry

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
