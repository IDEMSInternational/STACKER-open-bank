GOAL: Factorise a difference of two squares in two variables, x and y.
DESCRIPTION: The student sees an expression of the form c²x² − a²y² (for example 16x² − 49y²) and types its factorised form into one algebraic box `ans`. One part.
STRUCTURE: A single part marked by `prt1`, one node.
RANDOMIZATION: `cf1` is 3 or 4 and `cf2` equals it; `a` is an integer from 1 to 9 and `b` is −a, so the expression is (cf1·x + a·y)(cf1·x − a·y) expanded.
ANSWER TESTS: The answer is `ta`, Maxima's factor of the product. FacForm with variable x gives 1 to an equivalent factored answer and 0 otherwise.
FEEDBACK: No feedback of its own beyond FacForm's automatic messages. The worked solution applies a² − b² = (a − b)(a + b) with the two square roots found and gives the factored form. Penalty 0.1.
KEYWORDS: factorising, difference of two squares, two variables, binomial product, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
