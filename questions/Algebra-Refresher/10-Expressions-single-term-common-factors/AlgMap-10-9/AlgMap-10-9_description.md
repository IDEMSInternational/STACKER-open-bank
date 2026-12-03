GOAL: Factorise an expression by taking out a common bracket, treating the bracket as a single unit.
DESCRIPTION: The student sees x(y + k1) - k2(y + k1) and types the factorised form (x - k2)(y + k1) into one algebraic box. One part.
STRUCTURE: One part, one input `ans`, one tree `prt1` with a single node.
RANDOMIZATION: `k1` is 1 to 8 and `k2` is 2 to 9.
ANSWER TESTS: `prt1` uses FacForm in x against `ta` = factor(x(y + k1) - k2(y + k1)); an equivalent, factorised answer scores 1, the given expression scores 0. The word factor is forbidden.
FEEDBACK: No specific mistakes are recognised; a wrong answer scores 0. The worked solution shows the result and notes there is no need to expand the shared bracket. Penalty 0.1.
KEYWORDS: factorising, common bracket, common factors, grouping, distributive law, algebra refresher, pre-university algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
