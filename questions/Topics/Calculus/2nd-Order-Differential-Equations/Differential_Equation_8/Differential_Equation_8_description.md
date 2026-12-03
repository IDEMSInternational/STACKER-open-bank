GOAL: Solve an undamped second-order ODE with purely imaginary auxiliary roots subject to initial values y(0) and y'(0).
DESCRIPTION: The student solves n1 y'' + cc y = 0 with y(0) = n4 and y'(0) = n6, and enters the particular solution y(x) in one algebraic box `ans1`. One part. The answer is n4 cos(n2 x) + (n6/n2) sin(n2 x).
STRUCTURE: One part, one PRT `Result` with six nodes.
RANDOMIZATION: `n1` from 2 to 9, `n2` odd from 1 to 7, `n4` and `n6` from 1 to 3; `cc` = n1 n2^2.
ANSWER TESTS: Algebraically equivalent to `correctanswer` scores 1.
FEEDBACK: Otherwise partial credit with messages: 0.34 for satisfying the ODE, 0.33 for y(0), 0.33 for y'(0), each failure showing the student's value. The complex exponential form `wronganswer4` gets 0.8 with a request to simplify to a real expression; any other answer containing i gets the same request. Penalty 0. Worked solution: auxiliary equation, A cos + B sin form, A and B from the initial values.
KEYWORDS: second-order differential equations, simple harmonic motion, complex roots, initial value problem, particular solution, sine and cosine, Euler's formula, university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
