GOAL: Factorise a quadratic whose squared term has coefficient −1.
DESCRIPTION: The student sees an expanded quadratic of the form −v² + (a − b)v + ab and types its factorised form into one algebraic box `ans`. One part.
STRUCTURE: A single part marked by `prt1`, one node.
RANDOMIZATION: `v` is one of x, y, z, t; `a` and `b` are integers from 1 to 9 drawn independently; `cf1` is fixed at −1 and `cf2` at 1, so the expression is (−v + a)(v + b) expanded.
ANSWER TESTS: The answer is `ta`, Maxima's factor of the product, which appears as −(v − a)(v + b). FacForm with variable `v` gives 1 to an equivalent factored answer and 0 otherwise; a form such as (a − v)(v + b) should also count as factored.
FEEDBACK: No feedback of its own beyond FacForm's automatic messages. The worked solution takes out −1, matches the remaining monic quadratic with the sum and product of two numbers, and gives the factored form. Penalty 0.1.
KEYWORDS: factorising quadratics, negative leading coefficient, taking out a factor of −1, sum and product method, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
