GOAL: Substitute k = 0, 1, 2, 3 into a formula for a sequence to find its first four terms.
DESCRIPTION: The student is given u_k = k^a/b + k, with a power between 8 and 10 and a divisor between 6 and 8 (for example u_k = k^9/7 + k), and enters u_0, u_1, u_2 and u_3, each in its own algebraic box, as integers or simplified fractions.
STRUCTURE: Four independent parts, inputs `ans0` to `ans3`, each marked by its own PRT with the same name (`ans0` to `ans3`) and its feedback beside its box.
RANDOMIZATION: The power `a` is 8, 9 or 10; the divisor `b` is 6, 7 or 8. No condition.
ANSWER TESTS: Each PRT has one node testing algebraic equivalence with its answer: u_0 = 0 (`ta0`), u_1 = 1/b + 1 (`ta1`), u_2 = 2^a/b + 2 (`ta2`), u_3 = 3^a/b + 3 (`ta3`). Each scores 1 or 0. Floats are forbidden.
FEEDBACK: Right or wrong only. The worked solution lists the four values.
KEYWORDS: sequence, general term, nth term formula, first terms of a sequence, substitution, powers, fractions, arithmetic and geometric sequences, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
