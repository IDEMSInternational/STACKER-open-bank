GOAL: Differentiate a product of two cosines with the product rule.
DESCRIPTION: The student is asked for the derivative with respect to z of cos(z)·cos(mz), where m is a small random integer. One part, one algebraic box `ans1` taking the derivative as an expression in z.
STRUCTURE: A single part marked by one tree, `Result`.
RANDOMIZATION: `rdm` is drawn from the integers 2 to 6 and is the multiplier inside the second cosine. The variable `v` is fixed as z.
ANSWER TESTS: The right answer is the derivative of `p`, -sin(z)cos(mz) - m cos(z)sin(mz); any algebraically equivalent expression gets full marks (AlgEquiv against `ans1`).
FEEDBACK: Three mistakes score 0 with a hint: multiplying the two derivatives (told a product's derivative is not the product of derivatives, with the rule shown); the swapped form f·f' + g·g' (told the correct pattern); and the negative of the right answer (told a minus sign was probably lost in differentiating cos(mx)). A worked solution applies the product rule line by line and ends with the derivative.
KEYWORDS: product rule, differentiation, derivative of cosine, trigonometric functions, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
