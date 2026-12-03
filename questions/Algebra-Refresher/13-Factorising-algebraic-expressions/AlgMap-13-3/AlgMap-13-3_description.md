GOAL: Factorise a monic quadratic whose roots are positive integers.
DESCRIPTION: The student sees an expanded quadratic v² − (p + q)v + pq (a negative middle term, positive constant) and types its factorised form into one algebraic box `ans`. One part.
STRUCTURE: A single part marked by `prt1`, one node.
RANDOMIZATION: `v` is one of x, y, z, t; `a` and `b` are drawn independently from −1 to −9; `cf1` and `cf2` are fixed at 1.
ANSWER TESTS: The answer is `ta`, Maxima's factor of (v + a)(v + b). FacForm with variable `v` gives 1 to an equivalent factored answer and 0 otherwise.
FEEDBACK: No feedback of its own beyond FacForm's automatic messages. The worked solution explains the sum and product method and gives the factored form. Penalty 0.1.
KEYWORDS: factorising quadratics, monic quadratic, sum and product method, negative coefficients, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
