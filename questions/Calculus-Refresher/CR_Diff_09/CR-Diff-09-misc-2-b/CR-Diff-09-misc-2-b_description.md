GOAL: Differentiate e^v divided by v ln v using the quotient and product rules.
DESCRIPTION: With the variable v drawn from s, t or z, the student finds the derivative of e^v/(v ln v) and types it in one algebraic box `ans1`.
STRUCTURE: One part, one input, one tree `Result` with three nodes.
RANDOMIZATION: The variable `v` is one of s, t, z; nothing else is drawn.
ANSWER TESTS: The answer, equivalent to e^v (v ln v - ln v - 1)/(v^2 ln^2 v), is checked with the Diff answer test; any equivalent form is accepted.
FEEDBACK: The negative of the answer scores 0 with a lost-sign message; the derivative of ln v / e^v (`tu`) scores 0 with a message that the fraction was taken upside down; other wrong answers score 0 silently. The worked solution applies the quotient rule with g = v ln v and the product rule for dg/dv. Penalty 0.1.
KEYWORDS: quotient rule, product rule, derivative of e^x, derivative of ln, differentiation, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
