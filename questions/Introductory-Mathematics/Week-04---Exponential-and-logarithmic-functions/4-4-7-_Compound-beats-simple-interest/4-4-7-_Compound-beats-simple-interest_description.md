GOAL: The student compares compound and simple interest on the same investment and finds how much more compound interest earns.
DESCRIPTION: One part. For P pounds at a yearly rate i over t years, the student enters, to the nearest pound, the compound balance minus the simple balance in one algebraic box (`ans1`, decimals refused).
STRUCTURE: A single box marked by `prt1`; the key combines two computed balances.
RANDOMIZATION: `PP` is 200 to 600 in steps of 100, `tt` an integer 20 to 39, `ii` one of 0.01, 0.02, 0.03, 0.05, 0.1. `comp` and `simp` are the rounded balances and `ta1` = `comp` - `simp`.
ANSWER TESTS: `prt1` compares with `ta1` using the default test (algebraic equivalence); only the exact difference scores 1.
FEEDBACK: No feedback for wrong answers. The worked solution computes both balances and subtracts.
KEYWORDS: compound interest, simple interest, comparison, exponential versus linear growth, financial mathematics, rounding, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
