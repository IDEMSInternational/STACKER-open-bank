GOAL: Differentiate a product of two logarithms with the product rule.
DESCRIPTION: The student finds the derivative with respect to z of ln(az)·ln(bz), with a odd and b even small integers. One part, one algebraic box `ans1` for the derivative.
STRUCTURE: A single part marked by the tree `Result`.
RANDOMIZATION: `rdm1` is one of 1, 3, 5 and `rdm2` one of 2, 4, 6; they are the multipliers inside the two logarithms. The variable `v` is fixed as z.
ANSWER TESTS: The right answer is (ln(az) + ln(bz))/z in any form; the first node uses the Diff test with respect to `v`, so any equivalent derivative scores 1.
FEEDBACK: Multiplying the two derivatives scores 0 with a reminder of the product rule. A second node is meant to catch the f·f' + g·g' form, but here it can never fire (see problems). A worked solution applies the product rule step by step.
KEYWORDS: product rule, differentiation, natural logarithm, derivative of ln, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
