GOAL: The student solves a quadratic equation by factorising it and applying the zero product rule.
DESCRIPTION: Two boxes. The student sees an expanded quadratic equal to zero, types its factorised form into `ansf`, then gives both roots as a set, such as {x1, x2}, in `ans`.
STRUCTURE: Two parts, each with its own tree: `fac` marks the factorised form and `prt1` the solution set. The second part follows from the first but is marked independently.
RANDOMIZATION: `v` is one of x, y, z, t. `cf1` and `cf2` are integers from 1 to 5. `a` is an integer from −5 to 5 (zero allowed) and `b` a nonzero integer from −6 to 6.
ANSWER TESTS: `fac` uses the FacForm test with variable `v` against (cf1·v + a)(cf2·v + b), which needs an equivalent expression in factorised form. `prt1` checks the set against {ta1, ta2}, with ta1 = −a/cf1 and ta2 = −b/cf2, by algebraic equivalence.
FEEDBACK: FacForm gives STACK's own feedback on an unfactorised answer. `prt1` node 0 tells a student who left a question-mark placeholder in the set to replace it. Wrong roots score 0 silently. The worked solution factorises, sets each factor to zero and gives the set.
KEYWORDS: quadratic equations, factorising quadratics, zero product rule, roots, solution set, algebra refresher, secondary school, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
