GOAL: Find a parabola's equation from a graph showing its roots and y-intercept, then find the k that makes a given line tangent to it.
DESCRIPTION: A JSXGraph plot shows a parabola with its two roots labelled on the x-axis and its y-intercept marked. (a) The student types y = ... into an algebraic box (`ans1`). (b) Given a line y = (slope) x + k tangent to that parabola, the student types k (`ans2`).
STRUCTURE: Two parts, each with its own PRT (`prt1`, `prt2`); part (b) uses the parabola of part (a), but each is marked against its own key.
RANDOMIZATION: A base problem (y = -(x-1)(x+1) with tangent y = -4x + 5 at (2, -3)) is transformed by the map `T`: shift `tx` from -3..3 excluding 1 and -1 (which would put the y-intercept at the origin), horizontal scale `cx` = 1 or -1, vertical scale `cy` in -2..2 other than 0. The parabola `quad`, line `line`, roots `A`, `B`, y-intercept `C` and bounding box `BB` follow from it.
ANSWER TESTS: `prt1` checks `ans1` against `ta1` = `quad` with AlgEquiv; `prt2` checks `ans2` against `ta2` = `k_val`, the transformed line's constant term, with AlgEquiv.
FEEDBACK: No targeted feedback. The worked solution writes y = c(x - A)(x - B), finds c from the y-intercept, then sets the parabola equal to the line and solves discriminant = 0 for k, quoting the coefficients `da`, `db`, `dc`.
KEYWORDS: parabola from graph, roots, y-intercept, factored form, tangent line, discriminant, JSXGraph, quadratic functions, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
