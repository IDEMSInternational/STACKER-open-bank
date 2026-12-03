GOAL: Rewrite a quotient of products of consecutive integers as a quotient of factorials.
DESCRIPTION: The student expresses (11 × 10 × 9 × 8)/(4 × 3 × 2 × 1) in terms of factorials in one algebraic box; the intended answer is 11!/(4! × 7!). An answer with no factorial is refused at validation.
STRUCTURE: A single part: input `ans1` marked by `prt1`.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: `prt1` runs without simplification. Node 0 uses CasEqual against `ta1` = `n1`/`n2`, that is 11!/(4!*7!) exactly as written, for full marks. Otherwise node 1 tests algebraic equivalence: an equal value in another form scores 0 with a message that it is equivalent but not in the right form.
FEEDBACK: Equivalent answers not in the expected form get a message saying so, with 0. The custom validator `validate_contains_factorial` rejects answers without a factorial. The worked solution multiplies top and bottom by 7! to reach 11!/(4! × 7!).
KEYWORDS: factorial, factorial notation, quotient of factorials, products of consecutive integers, binomial coefficient, binomial theorem, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
