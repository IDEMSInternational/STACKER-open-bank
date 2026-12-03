GOAL: Factorise a two-term linear expression by taking out the highest common numerical factor.
DESCRIPTION: The student sees an expression k1 - cf1 v, both coefficients multiples of a common number, and types its factorised form into one algebraic box. One part.
STRUCTURE: One part, one input `ans`, one tree `prt1` with a single node.
RANDOMIZATION: `v` is one of x, y, z, t; `fac` is 2 to 7; `k1` and `cf1` are each `fac` times an integer from 1 to 6, so their common factor is at least `fac` and can be larger.
ANSWER TESTS: `prt1` uses the factored-form test (FacForm, in the variable `v`) against `ta` = factor(k1 - cf1 v): the answer must be equivalent and fully factorised; the expanded expression is marked wrong.
FEEDBACK: No specific mistakes are recognised; a wrong answer scores 0. The worked solution only states the factorised result. Penalty 0.1.
KEYWORDS: factorising, common factors, highest common factor, linear expressions, distributive law, algebra refresher, pre-university algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
