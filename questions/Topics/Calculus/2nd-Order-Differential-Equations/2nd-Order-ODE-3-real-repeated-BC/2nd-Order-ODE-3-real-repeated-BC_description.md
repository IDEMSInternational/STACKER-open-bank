GOAL: Find the general solution of a second-order ODE with a repeated auxiliary root, then the particular solution for given initial values.
DESCRIPTION: The student is given n1 y'' + n1 n2^2 y = 2 n1 n2 y'. Box 1 (`ans1`) takes the general solution y(t) with two constants; box 2 (`ans2`) takes the particular solution with the given y(0) and y'(0). Two parts, both algebraic.
STRUCTURE: Two parts with their own PRTs (`Result`, `Result2`); part 2 uses the same equation but is marked independently of part 1.
RANDOMIZATION: `n1` from 2 to 9, `n2` from 2 to 4 (the repeated root), `AA` and `BB` from 2 to 3; the particular solution is AA e^(n2 t) + BB t e^(n2 t), and the shown initial values are AA and n2 AA + BB.
ANSWER TESTS: Part 1 by properties: satisfies the ODE, exactly two constants, independent terms; scores 1. Part 2: 0.5 for matching y(0) and 0.5 for matching y'(0).
FEEDBACK: Part 1: not a solution gives 0 with the residual; wrong number of constants 0.5; dependent terms (e.g. A e^(n2 t) + B e^(n2 t)) 0.5, each with a message. Part 2: a message for each initial condition not met, showing the student's value. Penalty 0. Worked solution: standard form, (m - n2)^2 = 0, the form A e^(n2 t) + B t e^(n2 t), then the constants from the initial values.
KEYWORDS: second-order differential equations, repeated root, auxiliary equation, characteristic equation, general solution, initial value problem, particular solution, constant coefficients, university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
