GOAL: Factorise a monic quadratic whose roots are negative integers.
DESCRIPTION: The student sees an expanded quadratic v² + (a + b)v + ab with positive coefficients and types its factorised form, (v + a)(v + b), into one algebraic box `ans`. One part.
STRUCTURE: A single part marked by `prt1`, one node.
RANDOMIZATION: `v` is one of x, y, z, t; `a` and `b` are integers from 1 to 9 drawn independently; `cf1` and `cf2` are fixed at 1.
ANSWER TESTS: The answer is `ta`, Maxima's factor of the product. FacForm with variable `v` gives 1 to an equivalent factored answer and 0 otherwise.
FEEDBACK: No feedback of its own beyond FacForm's automatic messages. The worked solution explains finding two numbers with the given sum and product and gives the factored form. Penalty 0.1.
KEYWORDS: factorising quadratics, monic quadratic, sum and product method, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
