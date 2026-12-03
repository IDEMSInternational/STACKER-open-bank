GOAL: Factorise a difference of two cubes.
DESCRIPTION: The student sees an expression of the form a³x³ − c³y³ (for example 27x³ − 8y³) and types its factorised form into one algebraic box `ans`. One part.
STRUCTURE: A single part marked by `prt1`, one node.
RANDOMIZATION: `a` is 2 or 3; `b` is −1, −2 or −3, so the second cube is subtracted.
ANSWER TESTS: The answer is `ta`, Maxima's factor of the expression: a linear factor times an irreducible quadratic, with a constant in front when the magnitudes of a and b are equal. FacForm with variable x gives 1 to an equivalent factored answer and 0 otherwise.
FEEDBACK: No feedback of its own beyond FacForm's automatic messages. The worked solution recalls x³ − y³ = (x − y)(x² + xy + y²) and states the result without the intermediate step. Penalty 0.1.
KEYWORDS: factorising, difference of two cubes, cubic expressions, two variables, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
