GOAL: Find the coefficients a and b of a cos x + b sin x from its values at two given points, by solving simultaneous equations with exact trigonometric values.
DESCRIPTION: The function f(x) = a cos(x) + b sin(x) satisfies two given conditions f(A) = C and f(B) = D; the student enters a and b in two algebraic boxes. One part with two inputs.
STRUCTURE: One part with inputs `ans1` (a) and `ans2` (b), both marked by one PRT `prt1` with three nodes.
RANDOMIZATION: `A` is one of -pi, 0, pi (so sin A = 0); `B` is plus or minus one of pi/6, pi/4, pi/3, pi/2; `C` and `D` are integers from 2 to 5. Then a = C / cos(A) and b follows from the second equation.
ANSWER TESTS: Feedback variables `seq1` and `seq2` substitute the student's a and b into both conditions. Node 0: if both conditions hold (the sum of absolute errors is 0), full mark. Otherwise node 1 gives 0.5 if the first condition holds, and node 2 adds 0.5 if the second holds.
FEEDBACK: Each failed condition gets a message saying the answers do not satisfy the equation at that point; half marks per satisfied condition, so a wrong a with a b consistent with it can still earn credit on the second equation. Penalty 0.1, also set on nodes. The worked solution lists the exact sin and cos values, writes the two equations and gives a and b.
KEYWORDS: simultaneous equations, trigonometric functions, a cos x + b sin x, exact trigonometric values, determining coefficients, introductory university mathematics, first-year trigonometry

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
