GOAL: Derive the area of an isosceles triangle as half the square of the equal side times the sine of the apex angle.
DESCRIPTION: The student is asked for the area A of an isosceles triangle with equal sides x and apex angle θ, written in x and sin θ, and types one algebraic expression; a diagram with the bisector from the apex is given as a hint.
STRUCTURE: One part, one box `ans1`, one tree `prt1` with two nodes.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: The answer is `ta1` = x^2 sin(θ)/2. The first node checks algebraic equivalence (no marks on its own); the second replaces sin(theta) in the answer by a placeholder and compares with `ta1_aa`, so full marks need the answer written with sin θ itself, not a half-angle form.
FEEDBACK: An equivalent answer not written in sin θ (for example with sin(θ/2)cos(θ/2)) scores 0 with a message that it can be simplified; a non-equivalent answer scores 0 with no message. Penalty 0.1. The worked solution splits the triangle into two right-angled halves and uses the double-angle identity.
KEYWORDS: area of a triangle, isosceles triangle, half ab sin C, apex angle, double-angle formula, sine, right-angled triangle, trigonometry, introductory mathematics, secondary school

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
