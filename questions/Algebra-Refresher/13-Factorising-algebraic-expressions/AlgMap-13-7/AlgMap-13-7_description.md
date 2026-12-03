GOAL: Factorise a quadratic whose leading coefficient is not 1, with positive coefficients.
DESCRIPTION: The student sees an expanded quadratic from (c·v + a)(3v + b) (for example 6x² + 17x + 5) and types its factorised form into one algebraic box `ans`. One part.
STRUCTURE: A single part marked by `prt1`, one node.
RANDOMIZATION: `v` is one of x, y, z, t; `cf1` is 2 or 3; `cf2` is always 3 (rand(1) can only give 0); `a` and `b` are integers from 1 to 9 drawn independently.
ANSWER TESTS: The answer is `ta`, Maxima's factor of the product, with any common constant taken out in front. FacForm with variable `v` gives 1 to an equivalent factored answer and 0 otherwise.
FEEDBACK: No feedback of its own beyond FacForm's automatic messages. The worked solution sets up (cx + a)(dx + b) = cdx² + (da + cb)x + ab, matches coefficients, names the four values and gives the factored form. Penalty 0.1.
KEYWORDS: factorising quadratics, non-monic quadratic, leading coefficient not 1, matching coefficients, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
