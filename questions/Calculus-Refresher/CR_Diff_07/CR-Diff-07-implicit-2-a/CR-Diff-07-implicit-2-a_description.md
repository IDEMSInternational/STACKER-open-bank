GOAL: Find dy/dx by implicit differentiation of a relation between cos(2x) and tan(2y).
DESCRIPTION: For the curve cos(2x) - tan(2y) = 0 the student finds dy/dx by implicit differentiation and types it in one algebraic box `ans1`.
STRUCTURE: One part, one input, one tree `Result` with three nodes.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: The CAS works out `ans`, equivalent to -sin(2x) cos^2(2y), by substituting a function for y, differentiating and solving; it is checked with the Diff answer test. A form in x alone, -sin(2x)/(cos^2(2x) + 1) (`tans1`, using the relation itself), also earns full marks.
FEEDBACK: The negative of `ans` scores 0 with a sign hint; other wrong answers score 0 silently. The worked solution differentiates implicitly, rearranges, then uses sec^2 = tan^2 + 1 and the relation to write the derivative in x only. Penalty 0.1.
KEYWORDS: implicit differentiation, chain rule, derivative of tan, trigonometric identity sec^2 = 1 + tan^2, dy/dx, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
