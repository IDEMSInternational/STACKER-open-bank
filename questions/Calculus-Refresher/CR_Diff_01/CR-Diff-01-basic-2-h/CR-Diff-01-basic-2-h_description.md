GOAL: Differentiate tan(z/n) with the chain rule, giving (1/n)sec^2(z/n).
DESCRIPTION: A one-part calculus refresher exercise. The student sees tan(z/n), n from 2 to 6, and types the derivative with respect to z into one algebraic box `ans1`; the expected answer is (1/n)sec^2(z/n) or an equivalent.
STRUCTURE: One part, one input `ans1`, one PRT `Result` with four nodes.
RANDOMIZATION: `rdm` = 1/(rand(5)+2), so 1/2 to 1/6; `v` is fixed as z.
ANSWER TESTS: Node 0 uses the Diff test against diff(`p`,`v`) with variable `v`; any equivalent form scores 1.
FEEDBACK: Score 0 with feedback for: sec^2(z/n) without the factor (node 1); the negated answer (node 2); and node 3, meant for the argument lost (k sec^2(z)). The worked solution states the rule for tan and writes the result. Penalty 0.1.
KEYWORDS: differentiation, derivative of tangent, secant squared, chain rule, trigonometric functions, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
