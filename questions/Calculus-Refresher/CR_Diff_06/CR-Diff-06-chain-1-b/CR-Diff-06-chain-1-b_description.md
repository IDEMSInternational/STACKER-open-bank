GOAL: Differentiate a power of (1 - x^m) with the chain rule, keeping track of the sign.
DESCRIPTION: The student differentiates (1 - x^m)^n with respect to x. One part, one algebraic box `ans1` for the derivative.
STRUCTURE: A single part marked by the tree `Result`, which uses feedback variables `w1` and `w2` for the sign-flipped expression (1 + x^m)^n.
RANDOMIZATION: `rdm1` from 2 to 6 (the inner power m) and `rdm2` from 2 to 4 (the outer power n), both integers.
ANSWER TESTS: The right answer is -mn x^(m-1)(1 - x^m)^(n-1); the Diff test with respect to `v` accepts any equivalent form.
FEEDBACK: Three mistakes score 0 with a hint: differentiating (1 + x^m)^n instead (a lost minus sign), the exact negative of the right answer (check your signs), and leaving out the inner derivative (chain rule reminder). A worked solution multiplies the outer and inner derivatives.
KEYWORDS: chain rule, differentiation, composite functions, power of a polynomial, sign errors, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
