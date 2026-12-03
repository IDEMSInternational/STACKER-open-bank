GOAL: Completing a direct proof that the product of two odd integers is odd, and naming the lemma's hypothesis and conclusion.
DESCRIPTION: The lemma "if a and b are odd integers then ab is odd" is shown as a fill-in-the-blanks proof. The student picks from a dropdown (`ansp`) what kind of numbers k and l are in a = 2k+1, b = 2l+1; types three successive lines of the calculation of ab in algebraic boxes (`ans11` the substituted product (2k+1)(2l+1), `ans12` the expansion 4kl+2k+2l+1, `ans13` the form 2(2kl+k+l)+1); then picks the hypothesis (`ans2`) and the conclusion (`ans3`) from dropdowns of six statements each.
STRUCTURE: Four PRTs: `prtp` for the type of k and l, `prt1` for the three calculation boxes together, `prt2` for the hypothesis, `prt3` for the conclusion. The boxes are marked independently; the calculation lines follow each other but each is checked against its own fixed key.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: `prtp`: option B (integers). `prt1`: each of `ans11`, `ans12`, `ans13` is checked with EqualComAss against `ta11`, `ta12`, `ta13`, so the expression must have the same form up to order of terms and factors; each right line adds 0.333333. `prt2`: option E (a and b are odd). `prt3`: option D (ab is odd).
FEEDBACK: No feedback for particular mistakes. The worked solution states that k and l are integers, shows the three-line calculation, and names the hypothesis and conclusion.
KEYWORDS: direct proof, odd integers, product of odd numbers is odd, parity, fill in the blanks proof, hypothesis, conclusion, lemma, expanding brackets, introductory university mathematics, proof writing

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
