GOAL: Recognise a monic quadratic with no middle term as a difference of two squares and factorise it.
DESCRIPTION: The student sees v² − a² (for example x² − 49) and types its factorised form, (v − a)(v + a), into one algebraic box `ans`. One part.
STRUCTURE: A single part marked by `prt1`, one node.
RANDOMIZATION: `v` is one of x, y, z, t; `a` is an integer from 1 to 9 and `b` is −a; `cf1` and `cf2` are fixed at 1.
ANSWER TESTS: The answer is `ta`, Maxima's factor of (v + a)(v − a). FacForm with variable `v` gives 1 to an equivalent factored answer and 0 otherwise.
FEEDBACK: No feedback of its own beyond FacForm's automatic messages. The worked solution applies a² − b² = (a − b)(a + b) and gives the factored form. Penalty 0.1.
KEYWORDS: factorising, difference of two squares, quadratic expressions, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
