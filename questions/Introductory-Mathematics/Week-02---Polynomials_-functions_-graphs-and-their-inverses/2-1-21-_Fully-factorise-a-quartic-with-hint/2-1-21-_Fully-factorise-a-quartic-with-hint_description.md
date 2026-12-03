GOAL: Fully factorise a quartic given one root, by taking out that factor and spotting a second root of the cubic left.
DESCRIPTION: The student sees an expanded non-monic quartic and is told one root; they type its full factorisation into linear factors in one algebraic box (`ans1`).
STRUCTURE: One part, one input, one PRT (`prt1`) with a single node.
RANDOMIZATION: The quartic is (rdenom1 x - r1)(x-1)(x-r3)(x-r4) with `r1` from 1 to 4, `rdenom1` 2 or 3 chosen to avoid a common factor, `r2` fixed at 1, `r3` from -1 to -4, `r4` from -3 to 3 but not 0. `r4` can repeat another root.
ANSWER TESTS: `prt1` uses FacForm in x against `ta1`: the answer must be equivalent and in factored form, in any arrangement (constants taken out are accepted).
FEEDBACK: FacForm's own messages for an unfactored or non-equivalent answer; penalty 0.1. The worked solution takes out the given factor, spots x=1 in the cubic, factorises the quadratic.
KEYWORDS: factorising a quartic, factor theorem, given root, linear factors, roots of polynomials, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
