GOAL: Differentiate a negative integer power of cos(a x) with the chain rule.
DESCRIPTION: The student differentiates cos(a x)^(-n), shown as a displayed formula, with respect to x and types the derivative in one algebraic box `ans1`.
STRUCTURE: One part, one input, one tree `Result`.
RANDOMIZATION: a = `rdm1` is an integer from 2 to 5; the exponent `rdm3` is an integer from -5 to -2.
ANSWER TESTS: The answer, equivalent to n a sin(a x)/cos(a x)^(n+1), is checked with the Diff answer test (variable x); any equivalent form is accepted.
FEEDBACK: The outer derivative alone, -n cos(a x)^(-n-1), scores 0 with the chain-rule reminder that dg/dx was left out; other wrong answers score 0 silently. The worked solution sets g = cos(a x) and multiplies the derivative of g to the negative power by dg/dx. Penalty 0.1.
KEYWORDS: chain rule, negative exponent, power of cosine, composite function, differentiation, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
