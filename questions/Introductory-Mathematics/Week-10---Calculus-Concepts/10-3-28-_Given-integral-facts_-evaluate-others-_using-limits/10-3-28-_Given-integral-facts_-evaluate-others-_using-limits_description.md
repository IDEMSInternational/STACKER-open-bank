GOAL: Use additivity over intervals, reversal of limits and linearity of definite integrals to evaluate integrals from given values, and recognise a zero-width integral and an integral that cannot be found.
DESCRIPTION: Given four values (the integrals of f over [a, b] and [a, c], and of g over [a, b] and [b, c]), the student evaluates five integrals in a shuffled order: f over [b, c]; n f + m g over [a, b]; f - g over [a, c]; x f(x) over [a, b], which cannot be found (answer none); and x f(x) over [a, a], which is 0. Each answer goes into an algebraic box `ans1` to `ans5`. Five parts.
STRUCTURE: Five independent parts, each with its own input and PRT (`prt1` to `prt5`); `reordering` shuffles which integral appears in which part.
RANDOMIZATION: `a` from -4 to -1; `b` from `a`+1 to 2, not 0; `c` from `b`+1 to 5; `A` from 5 to 10; `B` from 5 to 15, not `A`; `C` from 1 to 15, not `A` or `B`; `D` from 1 to 15; `n` from 2 to 4; `m` from 2 to 5; the order of the five integrals is a random permutation.
ANSWER TESTS: The keys are B - A, nA + mC, B - (C + D), none and 0, in the drawn order, each tested by AlgEquiv. Validation is hidden for all inputs.
FEEDBACK: Right or wrong per part. The worked solution rewrites each integral in terms of the given ones and simplifies; for the zero-width and the not-enough-information parts it states the reason instead (located through `ans_zero` and `ans_none`). Penalty 0.1.
KEYWORDS: properties of definite integrals, additivity over intervals, reversing limits, linearity, zero-width interval, insufficient information, calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
