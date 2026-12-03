GOAL: Expand two binomial powers as far as the x^4 term and multiply the truncated expansions to find a term of the product.
DESCRIPTION: Part (a): the student writes (1 - x)^n1 and (1 + a x^2)^n2 each up to the term in x^4, in two algebraic boxes `ans1` and `ans2`. Part (b): told that the product begins with a given constant, x and x^2 part, the student gives the next term (the x^3 term) in a third box `ans3`. Three boxes.
STRUCTURE: Part (a) has two independent boxes marked by `prt1` and `prt2`; part (b), marked by `prt3`, uses the same expansions but does not read the student's (a) answers.
RANDOMIZATION: `a` is 2 or 3, `n1` from 5 to 9, `n2` from 10 to 14; `k` is fixed at 4. `ta1` and `ta2` are the truncated Taylor polynomials, `p3_s` the first three terms of their product and `ta3` its x^3 term.
ANSWER TESTS: `ans1` and `ans2`: algebraic equivalence to `ta1` and `ta2`. `ans3`: algebraic equivalence to `ta3`, the x^3 term with its coefficient.
FEEDBACK: In `prt1` and `prt2`, a wrong expansion that has correct coefficients up to x^4 but extra higher terms gets "too many terms?" and 0; one with one or two coefficients wrong (for example a missing x^4 term) gets 0.25 with no message; more errors get 0. `prt3` is right or wrong. There is no worked solution (the general feedback is empty). Penalty 0.1.
KEYWORDS: binomial expansion, truncated series, expanding up to a given power, product of expansions, binomial theorem, polynomial multiplication, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
