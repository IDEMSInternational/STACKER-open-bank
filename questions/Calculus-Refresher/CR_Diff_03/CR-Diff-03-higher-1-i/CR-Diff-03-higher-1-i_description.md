GOAL: Find the second derivative of sin(at)/a - ln(bt)/b.
DESCRIPTION: The student finds d²/dt² of a scaled sine minus a scaled logarithm; one part, one algebraic box `ans1`. Typing diff is forbidden.
STRUCTURE: One part with one input, marked by the PRT `Result`.
RANDOMIZATION: `rdm1` (a) and `rdm2` (b) are integers from 2 to 5; the variable is always t.
ANSWER TESTS: The Diff answer test (with respect to `v`) against -a·sin(at) + 1/(b t²), in any equivalent form, scores 1.
FEEDBACK: One mistake scores 0: stopping at the first derivative, with a hint to differentiate again. The worked solution differentiates twice. Penalty 0.1.
KEYWORDS: second derivative, higher derivatives, derivative of sine, derivative of ln, chain rule, calculus refresher

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
