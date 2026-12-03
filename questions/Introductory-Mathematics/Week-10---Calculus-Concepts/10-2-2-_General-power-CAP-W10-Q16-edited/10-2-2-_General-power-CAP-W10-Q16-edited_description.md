GOAL: Find the k-th derivative of x^n by repeated use of the power rule.
DESCRIPTION: The student is asked for the k-th derivative of x^n and enters it in one algebraic box `ans1`. The answer is n!/(n-k)!·x^(n-k). One part.
STRUCTURE: A single part with one tree, `prt1`.
RANDOMIZATION: `kval` is 2, 3 or 4; `nval` = kval + 1 + an integer 4 to 12, so n is always larger than k.
ANSWER TESTS: `prt1` checks `ans1` against `ta` = n!/(n-k)!·x^(n-k) with AlgEquiv; any equivalent form, such as an unevaluated product of factors, scores 1.
FEEDBACK: No specific mistakes are recognised. The worked solution differentiates once, twice, then shows the general falling-factorial product.
KEYWORDS: higher-order derivatives, k-th derivative, power rule, falling factorial, repeated differentiation, introductory calculus, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
