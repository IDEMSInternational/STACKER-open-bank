GOAL: Differentiate a power of a scaled exponential, (c·e^y)^m, by rewriting it as c^m·e^(my).
DESCRIPTION: The student finds d/dy of (e^y/k)^m; one part, one algebraic box `ans1`. The text suggests expanding the power first. Typing diff is forbidden.
STRUCTURE: One part with one input, marked by the PRT `Result`.
RANDOMIZATION: `rdm1` is 1/2 or 1/3; `rdm2` (the power m) is an integer from 2 to 5. The variable is always y.
ANSWER TESTS: The Diff answer test (with respect to `v`) against diff(p,v), that is m·c^m·e^(my), in any equivalent form, scores 1.
FEEDBACK: Three mistakes score 0, each with a hint: the constant c^m dropped; the exponent's factor lost (m·c^m·e^y); and the factor m missing in front (c^m·e^(my)). The worked solution pulls out c^m and differentiates e^(my). Penalty 0.1.
KEYWORDS: linearity of differentiation, constant multiple rule, exponential function, laws of indices, chain rule, derivative of e^(mx), calculus refresher

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
