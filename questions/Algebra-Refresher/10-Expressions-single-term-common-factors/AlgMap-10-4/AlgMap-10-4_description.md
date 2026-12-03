GOAL: Factorise a two-term expression whose common factor combines a number and a variable.
DESCRIPTION: The student sees cf1 x y + cf2 x^2 z and types the fully factorised form, with the numerical factor and x taken out, into one algebraic box. One part.
STRUCTURE: One part, one input `ans`, one tree `prt1` with a single node.
RANDOMIZATION: `fac` is 2 to 7; `cf1` and `cf2` are each `fac` times an integer from 1 to 6, so the numerical common factor is at least `fac`.
ANSWER TESTS: `prt1` uses FacForm in x against `ta` = factor(cf1 x y + cf2 x^2 z); an equivalent, fully factorised answer scores 1. The word factor is forbidden.
FEEDBACK: No specific mistakes are recognised; a wrong or partly factorised answer scores 0. The worked solution shows only the result. Penalty 0.1.
KEYWORDS: factorising, common factors, highest common factor, algebraic terms, powers of variables, algebra refresher, pre-university algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
