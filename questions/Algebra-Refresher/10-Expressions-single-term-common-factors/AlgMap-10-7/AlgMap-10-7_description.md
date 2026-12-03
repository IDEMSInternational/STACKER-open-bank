GOAL: Factorise a sum of two powers of the same variable, keeping the 1 left in the bracket.
DESCRIPTION: The student sees v^p1 + v^p2 with exponents differing by one and types the factorised form, the lower power times (v + 1), into one algebraic box. One part.
STRUCTURE: One part, one input `ans`, one tree `prt1` with two nodes: the factored-form check, then a check for one common slip.
RANDOMIZATION: `v` is one of x, y, z, t; `p1` is 2 to 5 and `p2` = `p1` - 1.
ANSWER TESTS: Node 0 uses FacForm in `v` against `ta` = factor(v^p1 + v^p2); an equivalent, fully factorised answer scores 1. The word factor is forbidden.
FEEDBACK: If the answer is equivalent to v^p1 alone (the 1 dropped from the bracket), node 1 scores 0 and reminds the student of the correct factorisation. Any other wrong answer scores 0 without a hint. The worked solution shows the result and stresses remembering the 1. Penalty 0.1.
KEYWORDS: factorising, common factors, powers, indices, laws of indices, algebra refresher, pre-university algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
