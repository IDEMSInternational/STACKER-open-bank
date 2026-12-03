GOAL: Factorise a quartic that is a quadratic in v².
DESCRIPTION: The student sees an expression of the form v⁴ + (a + b)v² + ab and types its factorised form, (v² + a)(v² + b), into one algebraic box `ans`. One part.
STRUCTURE: A single part marked by `prt1`, one node.
RANDOMIZATION: `v` is one of x, y, z, t; `a` and `b` are integers from 1 to 9 drawn independently; `cf1` and `cf2` are fixed at 1.
ANSWER TESTS: The answer is `ta`, Maxima's factor of the product. FacForm with variable `v` gives 1 to an equivalent factored answer and 0 otherwise.
FEEDBACK: No feedback of its own beyond FacForm's automatic messages. The worked solution substitutes u = v², factorises the quadratic in u and substitutes back. Penalty 0.1.
KEYWORDS: factorising, quartic, quadratic in disguise, substitution, biquadratic, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
