GOAL: Model the volume of an open-top box made by cutting equal squares from the corners of a rectangular sheet, then evaluate that volume for one cut size.
DESCRIPTION: The student is given a sheet of `aa` by `bb` centimetres with a square of side x cut from each corner. In the first box (`ans1`, algebraic) they give the volume as an expression in x; in the second (`ans2`, algebraic) they give the volume when the cut is `cc`. Two parts, each with its own feedback.
STRUCTURE: Two parts in sequence: part 2 substitutes the given cut into the formula from part 1, but each part is marked on its own (`prt1`, `prt2`), so an error in part 1 does not carry into part 2.
RANDOMIZATION: `aa` is an integer from 20 to 29, `bb` from 10 to 19, `cc` from 1 to 8; no condition links them.
ANSWER TESTS: Part 1: `prt1` compares with EqualComAss against the expanded cubic `ta1` = expand((aa-2x)(bb-2x)x), so only that expanded polynomial, up to the order of terms, is accepted. Part 2: `prt2` uses algebraic equivalence against the number `ta2`, the cubic evaluated at x = `cc`.
FEEDBACK: No mistake is recognised; a wrong answer scores 0 with no hint. The worked solution names the length, depth and height left after the cuts, writes V as their product and its expansion, then substitutes the given cut. Penalty 0.1.
KEYWORDS: volume of a box, open box, cut corners, modelling with polynomials, cubic polynomial, expanding brackets, substitution, introductory university mathematics, functions and polynomials

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
