GOAL: Rewrite a sum and difference of factorials as a positive integer times a factorial by factoring out the smallest factorial.
DESCRIPTION: The student writes 10! - 9! + 8! as a positive integer times a factorial, filling two algebraic boxes laid out as [integer] × [n]!. The intended answer is 82 × 8!.
STRUCTURE: One PRT `prt1` marks both boxes: `ans1` (the multiplier) and `ans2` (the number inside the factorial).
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: Node 0 tests `ans1` for algebraic equivalence with `ta1` = 82 (0.5); node 1 then tests `ans2` against `ta2` = 8 and adds 0.5. Each box earns its half independently.
FEEDBACK: No messages for mistakes. The worked solution writes 10! and 9! as multiples of 8! and factors out 8! to get 8!(90 - 9 + 1) = 82 × 8!.
KEYWORDS: factorial, factoring out a common factor, sum of factorials, rewriting as a product, binomial theorem, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
