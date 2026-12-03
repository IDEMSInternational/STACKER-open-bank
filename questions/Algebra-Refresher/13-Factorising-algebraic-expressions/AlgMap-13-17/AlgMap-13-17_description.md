GOAL: Factorise a difference of two squares whose terms are themselves binomials.
DESCRIPTION: The student sees (a + b)² − (a + c)² and types its factorised form, (2a + b + c)(b − c), into one algebraic box `ans`. One part.
STRUCTURE: A single part marked by `prt1`, one node.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: The answer is `ta`, Maxima's factor of the expression. FacForm with variable a gives 1 to an equivalent factored answer and 0 otherwise; the unchanged expression scores 0.
FEEDBACK: No feedback of its own beyond FacForm's automatic messages. The worked solution substitutes u = a + b and v = a + c, factorises u² − v² and simplifies each bracket. Penalty 0.1.
KEYWORDS: factorising, difference of two squares, substitution, three variables, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
