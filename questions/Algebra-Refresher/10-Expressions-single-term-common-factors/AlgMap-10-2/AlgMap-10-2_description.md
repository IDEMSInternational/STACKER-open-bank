GOAL: Factorise a two-term expression in x and y by taking out the common numerical factor of the coefficients.
DESCRIPTION: The student sees cf1 x + cf2 y, with both coefficients multiples of a shared number, and types the factorised form into one algebraic box. One part.
STRUCTURE: One part, one input `ans`, one tree `prt1` with a single node.
RANDOMIZATION: `fac` is 2 to 7; `cf1` and `cf2` are each `fac` times an integer from 1 to 6, so the common factor can exceed `fac`.
ANSWER TESTS: `prt1` uses FacForm in the variable x against `ta` = factor(cf1 x + cf2 y); an equivalent, fully factorised answer scores 1, the original sum scores 0.
FEEDBACK: No specific mistakes are recognised; a wrong answer scores 0. The worked solution shows only the factorised result. Penalty 0.1.
KEYWORDS: factorising, common factors, highest common factor, HCF, two variables, distributive law, algebra refresher, pre-university algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
