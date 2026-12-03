GOAL: Solve an equation that is a quadratic in e^x with two positive roots, giving both solutions as natural logarithms.
DESCRIPTION: The student sees the expanded form of (e^x - p)(e^x - q) = 0 and enters the two solutions, one per box, each as ln of an integer. Two algebraic boxes, marked together.
STRUCTURE: One part with two inputs, `ans1` and `ans2`, marked together by `prt1`.
RANDOMIZATION: `aa` from 2 to 4 and `bb` from 5 to 9, so the roots are always distinct.
ANSWER TESTS: `prt1` compares the set of the two answers with the set {`ta1`, `ta2`} = {ln(aa), ln(bb)} by algebraic equivalence, so order does not matter; the same root twice is marked wrong; 1 mark for both, nothing for one.
FEEDBACK: No mistakes are recognised and there is no PRT feedback text. The worked solution substitutes y = e^x, factorises and takes logs of each root.
KEYWORDS: quadratic in e^x, exponential equation, substitution, factorising, natural logarithm, two solutions, introductory mathematics, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
