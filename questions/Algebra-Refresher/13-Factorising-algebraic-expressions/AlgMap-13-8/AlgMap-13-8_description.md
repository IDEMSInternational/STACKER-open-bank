GOAL: Factorise a quadratic whose leading coefficient is not 1, where both roots are positive.
DESCRIPTION: The student sees an expanded quadratic from (c·v + a)(3v + b) with a and b negative (a negative middle term, positive constant) and types its factorised form into one algebraic box `ans`. One part.
STRUCTURE: A single part marked by `prt1`, one node.
RANDOMIZATION: `v` is one of x, y, z, t; `cf1` is 2 or 3; `cf2` is always 3; `a` and `b` are drawn independently from −1 to −9.
ANSWER TESTS: The answer is `ta`, Maxima's factor of the product, with any common constant taken out. FacForm with variable `v` gives 1 to an equivalent factored answer and 0 otherwise.
FEEDBACK: No feedback of its own beyond FacForm's automatic messages. The worked solution matches coefficients with (cx + a)(dx + b), names the four values and gives the factored form. Penalty 0.1.
KEYWORDS: factorising quadratics, non-monic quadratic, leading coefficient not 1, negative coefficients, matching coefficients, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
