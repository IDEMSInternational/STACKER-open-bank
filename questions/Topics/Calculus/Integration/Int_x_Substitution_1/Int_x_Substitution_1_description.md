GOAL: Integrate k x^n1 (x^k - n3)^(n2/m) by spotting that the first factor is the derivative of the inner function.
DESCRIPTION: The student evaluates an indefinite integral of a power of x times a fractional power of x^k - n3, where k = n1 + 1, and types the antiderivative with a constant in one algebraic box `ans1`. The answer is `q` (x^k - n3)^(1/q) + c, with `p` = n2/m and `q` = 1/(p + 1).
STRUCTURE: One part, one input, one PRT `Result`.
RANDOMIZATION: `n1` is an integer from 2 to 6, `n2` from 1 to 8 and `n3` from 1 to 9; `k` = n1 + 1 and `m` = 2 n2 + 1, so the exponent n2/m is already in lowest terms.
ANSWER TESTS: Node 0 uses the Int test against `correctanswer` with respect to x, which requires a constant: 1. Node 1 checks whether the answer is the derivative of `f`: 0 either way.
FEEDBACK: Node 1 records the "differentiated instead" mistake but shows no message; the student appears to see only the Int test's own feedback. The worked solution substitutes u = x^k - n3 and uses the power rule.
KEYWORDS: indefinite integral, integration by substitution, reverse chain rule, fractional power, power rule, constant of integration, calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
