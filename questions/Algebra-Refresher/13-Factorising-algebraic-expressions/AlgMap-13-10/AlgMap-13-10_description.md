GOAL: Recognise a perfect-square quadratic and write it as a squared bracket.
DESCRIPTION: The student sees the expansion of (cf1 v + a)^2, a perfect square, and types its factorised form into one algebraic box. One part.
STRUCTURE: One part, one input `ans`, one tree `prt1` with a single node.
RANDOMIZATION: `v` is one of x, y, z, t; `cf1` is 3 or 4 with `cf2` equal to it; `a` is 1 to 9 with `b` equal to it.
ANSWER TESTS: `prt1` uses FacForm in `v` against `ta` = factor((cf1 v + a)^2); an equivalent, fully factorised answer scores 1. When `cf1` and `a` share a factor, the number must be taken out of the bracket (for example 9(v + 1)^2 rather than (3v + 3)^2).
FEEDBACK: No specific mistakes are recognised; a wrong answer scores 0. The worked solution spots the square, twice the product, square pattern and gives the squared form with constants removed. Penalty 0.1.
KEYWORDS: factorising quadratics, perfect squares, square of a binomial, completing patterns, algebra refresher, pre-university algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
