GOAL: Factorise a sum of two cubes.
DESCRIPTION: The student sees an expression a³x³ + b³y³ with numerical a and b (for example 8x³ + 27y³) and types its factorised form into one algebraic box `ans`. One part.
STRUCTURE: A single part marked by `prt1`, one node.
RANDOMIZATION: `a` is 2 or 3; `b` is an integer from 1 to 3.
ANSWER TESTS: The answer is `ta`, Maxima's factor of the expression: a linear factor times an irreducible quadratic, with a constant in front when a = b. FacForm with variable x gives 1 to an equivalent factored answer and 0 otherwise.
FEEDBACK: No feedback of its own beyond FacForm's automatic messages. The worked solution recalls x³ + y³ = (x + y)(x² − xy + y²) and applies it. Penalty 0.1.
KEYWORDS: factorising, sum of two cubes, cubic expressions, two variables, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
