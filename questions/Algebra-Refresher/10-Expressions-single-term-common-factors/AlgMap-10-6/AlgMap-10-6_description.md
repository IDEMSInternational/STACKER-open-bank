GOAL: Factorise a three-term expression in x and y by taking out a common factor made of a number and y.
DESCRIPTION: The student sees cf1 x y + cf2 y^2 - cf3 y, where the coefficients are one, two and three times the same number, and types the factorised form into one algebraic box. One part.
STRUCTURE: One part, one input `ans`, one tree `prt1` with a single node.
RANDOMIZATION: Only `fac` is drawn, from 2 to 5; `cf1`, `cf2`, `cf3` are `fac`, 2 `fac`, 3 `fac`, so the answer is always fac y (x + 2y - 3).
ANSWER TESTS: `prt1` uses FacForm in y against `ta`; an equivalent, fully factorised answer scores 1. The word factor is forbidden.
FEEDBACK: No specific mistakes are recognised; a wrong answer scores 0. The worked solution shows only the result. Penalty 0.1.
KEYWORDS: factorising, common factors, three terms, polynomials in two variables, algebra refresher, pre-university algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
