GOAL: Recognise an expanded quadratic with no middle term as a difference of two squares and factorise it.
DESCRIPTION: The student sees an expression of the form c²v² − a² (for example 9x² − 25) and types its factorised form into one algebraic box `ans`. One part.
STRUCTURE: A single part marked by one potential response tree `prt1` with one node.
RANDOMIZATION: The variable `v` is drawn from x, y, z, t; `cf1` is 3 or 4 and `cf2` equals it; `a` is an integer from 1 to 9 and `b` is −a, so the expression is (cf1·v + a)(cf1·v − a) expanded.
ANSWER TESTS: The answer is `ta`, Maxima's factor of the product. FacForm with variable `v` checks that the answer is equivalent to it and is written in factored form; that gives 1, anything else 0.
FEEDBACK: No feedback of its own; FacForm's automatic messages appear, since the node is not quiet. The worked solution names the difference-of-two-squares rule, identifies the two square roots and gives the factored form. Penalty 0.1 per wrong try.
KEYWORDS: factorising, difference of two squares, quadratic expressions, conjugate brackets, algebra refresher, secondary school algebra, university entry mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
