GOAL: Find the constants a and b of a first-order linear recurrence u_{n+1} = a u_n + b from its first three terms by solving two simultaneous equations.
DESCRIPTION: The student is given integer values of u_1, u_2 and u_3 for a sequence with u_{n+1} = a u_n + b and enters a and b in two algebraic boxes; either may be a fraction.
STRUCTURE: Two parts from one system of equations: a in `ans1` (marked by `prt1`) and b in `ans2` (marked by `prt2`), marked independently.
RANDOMIZATION: `u1` and `u2` are integers from 1 to 10 and `u3` from 1 to 20, drawn independently with no condition.
ANSWER TESTS: `ta1` and `ta2` come from solving `eqn1` (u2 = a u1 + b) and `eqn2` (u3 = a u2 + b), so a = (u3-u2)/(u2-u1). Each box is tested for algebraic equivalence with its answer, scoring 1 or 0. Floats are forbidden.
FEEDBACK: Right or wrong only. The worked solution shows the two equations and the values of a and b.
KEYWORDS: recurrence relation, first-order linear recurrence, sequence defined recursively, simultaneous linear equations, finding constants, arithmetic and geometric sequences, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
