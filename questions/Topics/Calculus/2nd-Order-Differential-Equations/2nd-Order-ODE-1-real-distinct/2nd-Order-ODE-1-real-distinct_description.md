GOAL: Find the general solution of a second-order linear homogeneous ODE with constant coefficients whose auxiliary equation has two distinct real roots.
DESCRIPTION: The student solves n1 y'' - bc y' = cc y and enters y(t) with two arbitrary constants in one algebraic box `ans1` (the word solve is forbidden). One part.
STRUCTURE: One part, one PRT `Result`.
RANDOMIZATION: `n1` from 2 to 9, `n2` from 6 to 11, `n3` from 1 to 5; `bc` = n1(n2-n3) and `cc` = n1 n2 n3, so the roots are n2 and -n3, always distinct and real.
ANSWER TESTS: Marked by properties: the answer must satisfy the ODE on substitution, contain exactly two constants (any letters other than t) and have two linearly independent parts; then it scores 1. Any constant names and any order are accepted.
FEEDBACK: Not a solution: 0, showing the non-zero residual; if it would satisfy the equation with x in place of t, a message says the wrong variable was used. A solution with the wrong number of constants: 0.75 with a message. Two constants but dependent terms: 0.5 with a message. Penalty 0. Worked solution: substitute e^(mt), solve the auxiliary quadratic, write A e^(m1 t) + B e^(m2 t).
KEYWORDS: second-order differential equations, linear ODE with constant coefficients, auxiliary equation, characteristic equation, distinct real roots, general solution, exponential solutions, linear independence, university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
