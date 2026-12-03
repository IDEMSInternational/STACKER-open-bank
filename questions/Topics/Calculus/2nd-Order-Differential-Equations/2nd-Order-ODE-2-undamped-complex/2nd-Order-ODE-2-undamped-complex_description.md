GOAL: Find the general solution of an undamped second-order ODE whose auxiliary roots are purely imaginary.
DESCRIPTION: The student solves n1 y'' + cc y = 0 and enters y(t) with two arbitrary constants in one algebraic box `ans1`; the expected form is A cos(n2 t) + B sin(n2 t). One part.
STRUCTURE: One part, one PRT `Result`.
RANDOMIZATION: `n1` from 2 to 9 and `n2` from 1 to 7, with `cc` = n1 n2^2, so the roots are plus and minus n2 i.
ANSWER TESTS: Marked by properties: the answer must satisfy the ODE and contain exactly two constants; amplitude-phase forms and complex exponential forms are accepted by the test cases.
FEEDBACK: Not a solution: 0, showing the residual. A solution with the wrong number of constants: 0.75 with a message. Two constants but dependent terms: a message that the parts are not linearly independent. Penalty 0. Worked solution via the auxiliary equation and the e^(at)(A cos bt + B sin bt) form.
KEYWORDS: second-order differential equations, simple harmonic motion, undamped oscillator, complex roots, auxiliary equation, characteristic equation, general solution, sine and cosine, university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
