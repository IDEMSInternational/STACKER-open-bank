GOAL: Find dx/dy for a curve given by parametric equations in cosine and tangent.
DESCRIPTION: Given x = cos(a t) and y = tan(b t), the student gives dx/dy in terms of t in one algebraic box `ans1`.
STRUCTURE: One part, one input, one tree `Result` with five nodes.
RANDOMIZATION: a = `rdm1` and b = `rdm2` are integers from 2 to 5.
ANSWER TESTS: The answer -a sin(a t)/(b sec^2(b t)) is checked with the Diff answer test (variable t); any equivalent form is accepted.
FEEDBACK: Four mistakes score 0 with a message: the negative of the answer, dy/dx (the reciprocal), dy/dt alone and dx/dt alone. Other wrong answers score 0 silently. The worked solution divides dx/dt by dy/dt and factorises. Penalty 0.1.
KEYWORDS: parametric differentiation, parametric equations, dx/dy, derivative of tan, derivative of cos, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
