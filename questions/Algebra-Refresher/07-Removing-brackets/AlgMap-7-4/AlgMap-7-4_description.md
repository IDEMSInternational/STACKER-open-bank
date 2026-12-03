GOAL: Expand a single bracket multiplied by a signed number, keeping track of signs.
DESCRIPTION: The student sees an expression k1(k2 + cf1·v), for example −3(2 − 5x), and enters the expanded linear expression in one algebraic box `ans`. One part.
STRUCTURE: A single part with one input and `prt1`, a two-node tree.
RANDOMIZATION: `v` is x, y or t. `k1` and `cf1` are whole numbers from 2 to 9 and `k2` from 1 to 8, each given a random sign.
ANSWER TESTS: Node 0 compares `ans` with `ta`, the expanded expression, by EqualComAss for full marks. Node 1 appears to test algebraic equivalence with `ta`, catching the unexpanded form. The word expand is forbidden.
FEEDBACK: An equivalent but unexpanded answer scores 0 with a message that it is not fully expanded. The general feedback states a(b+c) = ab + ac, warns about signs, and shows both products. Penalty 0.1.
KEYWORDS: expanding brackets, distributive law, removing brackets, negative numbers, linear expressions, algebra refresher, pre-university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
