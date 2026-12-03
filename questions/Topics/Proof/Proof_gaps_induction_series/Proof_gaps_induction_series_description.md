GOAL: Complete a proof by induction that the sum of (2k-1)^3 for k from 1 to n equals n^2(2n^2 - 1).
DESCRIPTION: A proof with gaps is shown. For the base case the student enters the values of both sides at n = 1 (numerical boxes `ans1` and `ans2`). In the induction step they rewrite the sum to n+1 as the sum to n plus the next term (`ans3`, algebraic, with a syntax hint), choose the justification of the next line from a dropdown (`ans4`), and write the final expression as the right-hand side of P(n+1) (`ans5`).
STRUCTURE: Base case, then induction step; four trees: `prtbase` for the two base-case boxes (worth 2), `prtind` (worth 3), `prtindjustify` and `prtind2`.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: `ans1` and `ans2` must each be 1, by EqualComAss, for half of `prtbase`; `ans3` must contain the unevaluated sum to n as a summand (0.5) and then match the model by EqualComAss (1), or by AlgEquiv with a comment (1); `ans4` the option B, by the induction hypothesis; `ans5` AlgEquiv to (n+1)^2 (2(n+1)^2 - 1), with simplification off.
FEEDBACK: Asks for unsimplified base-case values to be simplified to a single number; says the sum to n must appear explicitly so the hypothesis can be applied; comments when an equivalent but over-simplified form is given; asks for the last line to be written in n+1. The worked solution gives the complete proof and general advice on induction proofs for sums.
KEYWORDS: proof by induction, mathematical induction, sum of cubes, series, sigma notation, base case, induction hypothesis, introduction to proof, first-year university, A-level further maths

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
