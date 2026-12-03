GOAL: Proving a statement about parity by proving its contrapositive.
DESCRIPTION: The lemma "for an integer n, if n^2 - 4n + 5 is even then n is odd" is shown as a fill-in-the-blanks proof. The student picks the contrapositive from a dropdown of six statements (`ans1`), types n in terms of an integer k when n is even (`ans2`, 2k), types the substituted quadratic (`ans31`, (2k)^2 - 4(2k) + 5), types the bracket in 2( ... ) + 1 (`ans32`, 2k^2 - 4k + 2), and picks odd or even from a dropdown (`ans4`).
STRUCTURE: Four PRTs: `prt1` for the contrapositive, `prt2` for n = 2k, `prt3` for the two calculation boxes (half each), `prt4` for the final parity.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: `prt1`: option E (if n is even then the quadratic is odd). `prt2`: `ans2` algebraically equivalent to 2k. `prt3`: `ans31` and `ans32` checked with EqualComAss (same form up to order) against `ta31` and `ta32`, 0.5 each. `prt4`: option A (odd).
FEEDBACK: No feedback for particular mistakes. The worked solution recalls that the contrapositive of A implies B is not B implies not A, applies it, and shows the calculation.
KEYWORDS: contrapositive, proof by contrapositive, parity, even and odd integers, quadratic expression, fill in the blanks proof, implication, negation, introductory university mathematics, proof writing

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
