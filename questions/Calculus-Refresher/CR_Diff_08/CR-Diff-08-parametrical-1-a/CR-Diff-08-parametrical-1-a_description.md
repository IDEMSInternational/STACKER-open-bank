GOAL: Find dy/dx for a curve given by parametric equations in sine and cosine.
DESCRIPTION: Given x = sin(k t) and y = cos(k t), the student gives dy/dx in terms of t in one algebraic box `ans1`.
STRUCTURE: One part, one input, one tree `Result` with five nodes.
RANDOMIZATION: k = `rdm1` is an integer from 1 to 4.
ANSWER TESTS: The answer, the factored quotient of dy/dt by dx/dt (equal to -sin(k t)/cos(k t)), is checked with the Diff answer test (variable t); any equivalent form is accepted.
FEEDBACK: Four mistakes score 0 with a message: the negative of the answer, dx/dy, dy/dt alone and dx/dt alone. Other wrong answers score 0 silently. The worked solution states dy/dx = (dy/dt)/(dx/dt), differentiates both and simplifies. Penalty 0.1.
KEYWORDS: parametric differentiation, parametric equations, dy/dx, derivatives of sine and cosine, chain rule, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
