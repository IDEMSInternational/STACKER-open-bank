GOAL: Differentiate tan(kz), with k a multiple of pi, giving k sec^2(kz).
DESCRIPTION: A one-part calculus refresher exercise. The student sees tan(kz), k = n pi with n from 2 to 6, and types the derivative with respect to z into one algebraic box `ans1`; the expected answer is k sec^2(kz) or any equivalent, such as k/cos^2(kz).
STRUCTURE: One part, one input `ans1`, one PRT `Result` with four nodes.
RANDOMIZATION: `rdm` = pi*(rand(5)+2), so 2pi to 6pi; `v` is fixed as z.
ANSWER TESTS: Node 0 uses the Diff test against diff(`p`,`v`) with variable `v`; any equivalent form scores 1.
FEEDBACK: Score 0 with feedback for: sec^2(kz) without the factor (node 1); -k sec^2(kz) (node 2); and node 3, meant for k sec^2(z) with the argument lost. The worked solution states that tan differentiates to sec^2 and writes the result. Penalty 0.1.
KEYWORDS: differentiation, derivative of tangent, secant squared, chain rule, trigonometric functions, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
