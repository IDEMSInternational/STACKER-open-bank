GOAL: The student adds two algebraic fractions whose quadratic denominators share a linear factor, using the lowest common denominator.
DESCRIPTION: One part. The student sees n1/d1 + n2/d2, where d1 expands (v + a)(v + c) and d2 expands (v + b)(v + c), with a hint to factorise. The answer, one fraction over (v + a)(v + b)(v + c), goes into one algebraic box `ans`.
STRUCTURE: A single part marked by one tree, `prt1`.
RANDOMIZATION: `v` is one of x, y, z, t. `a` is ±1, ±4 or ±7, `b` is ±2, ±5 or ±8, `c` is ±3, ±6 or ±9, so the three factors are always distinct. `n1` is an integer from 1 to 5 and `n2` a nonzero integer from −5 to 5.
ANSWER TESTS: The key `ta` is the factorised sum. `prt1` gives 1 at node 0 if SingleFrac finds the answer a single fraction equivalent to `ta`.
FEEDBACK: Node 1 recognises the classic slip of adding numerators and denominators, (n1 + n2)/(d1 + d2), but shows no message: it scores 0 with only an answer note. Other wrong answers also score 0 silently. The worked solution factorises the denominators, explains why the shared factor is needed only once, and combines over the common denominator.
KEYWORDS: adding algebraic fractions, lowest common denominator, factorising denominators, single fraction, rational expressions, algebra refresher, secondary school, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
